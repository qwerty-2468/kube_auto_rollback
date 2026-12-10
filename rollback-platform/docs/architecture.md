# Architecture

This document describes how the platform is built and why. The reasoning behind
each choice, and the alternatives that were considered, are discussed in more
detail in chapters 3 and 4 of the thesis.

## Hosts

```
 control machine                     prgdlv-auto (host services)
 Ansible, kubectl, Helm,             Gitea: rollback-platform, demo
 SOPS + age key, trial runner        container registry, CI runner
          │                                   │
          │            VPN, *.dev.internal    │  Argo CD pulls Git,
          ▼                                   ▼  k3s pulls images
 prgdlv-test: k3s, single node
 ┌──────────────────────────────────────────────────────────────┐
 │ Istio ingress gateway (ports 80/443 via ServiceLB),          │
 │ TLS with a wildcard certificate from cert-manager            │
 │    │                                                         │
 │    ├─ VirtualService demo: weights and mirror set by Rollouts│
 │    │    ├─ demo-stable ── stable pods (Envoy sidecars)       │
 │    │    └─ demo-canary ── canary pods (Envoy sidecars)       │
 │    └─ VirtualService demo-bg ── demo-bg-active / -preview    │
 │                                                              │
 │ Argo CD · Argo Rollouts · cert-manager · istiod              │
 │ Prometheus · Grafana · Kiali                                 │
 └──────────────────────────────────────────────────────────────┘
```

The cluster runs on one VM with 8 GB RAM and 4 CPUs. Gitea, its container
registry and its CI runner run as host services on a second VM, outside
Kubernetes: the cluster takes its whole configuration from Git, so a Git server
inside the cluster would make the cluster depend on Git and Git on the cluster,
and a fresh cluster could not be bootstrapped. The hosts are not publicly
reachable; they are connected by a VPN, which also resolves the names under
`*.dev.internal` (see [dns.md](dns.md)).

There is no high availability: a single node with one replica of every
component. Automated rollback protects against faulty releases, not against the
loss of the VM, which is recovered by rebuilding it from this repository.

## Two layers

The **bootstrap layer** (Ansible, run from the control machine) creates only what
cannot come from Git:

1. `playbooks/01-k3s.yml` runs the official k3s collection with one host in the
   `server` group, which creates a single-node cluster. Traefik is disabled
   (Istio is the ingress), ServiceLB stays on to expose the Istio gateway on
   ports 80 and 443. Gitea's registry speaks plain HTTP, so `registries.yaml`
   declares it as an HTTP mirror, and k3s is restarted when that file changes.
   The kubeconfig is merged into the control machine's under the context
   `k3s-dev`.
2. `playbooks/02-bootstrap.yml` (role `argocd_bootstrap`) creates the namespaces
   and the Secrets that come from SOPS (the root CA, the Grafana admin password
   and Kiali's signing key), because Argo CD cannot decrypt SOPS. It then
   installs Argo CD with Helm and applies the root Application.

From then on the **GitOps layer** owns the cluster. The root Application points
at `gitops/clusters/dev/`, which holds one Application per component, with
automated sync, pruning and self-heal. Ansible is not needed again until the VM
is rebuilt.

## Components and versions

| Sync wave | Application | Chart | Version |
|---|---|---|---|
| (Ansible) | Argo CD | `argo-cd` | 10.10.3 (Argo CD v3.5.5) |
| 0 | cert-manager | `cert-manager` | v1.21.2 |
| 1 | istio-base | `base` | 1.30.6 |
| 2 | istiod | `istiod` | 1.30.6 |
| 3 | istio-ingressgateway | `gateway` | 1.30.6 |
| 3 | networking | manifests: ClusterIssuer, Certificate, Gateway, UI routes | |
| 4 | prometheus | `prometheus` | 29.37.0 |
| 4 | grafana | `grafana` (grafana-community) | 13.7.0 |
| 4 | kiali | `kiali-server` | 2.33.0 |
| 5 | argo-rollouts | `argo-rollouts` | 2.43.7 |
| 6 | demo, demo-bg | manifests (Kustomize) | |

k3s is v1.36.5+k3s1. The Ansible collections are pinned in
`ansible/requirements.yml`.

Argo CD is configured to report the health of child Applications, so each sync
wave waits until the previous one is healthy. Helm-based Applications have two
sources: the chart at a pinned version, and this repository as `$values` for the
values files. Settings that belong to the environment rather than to the
component are in small `values-dev.yaml` files.

### Istio

- Sidecar mode; injection only in the application namespaces (`demo`, `demo-bg`).
- `PeerAuthentication` `STRICT` in the application namespaces.
- The ingress gateway is its own Helm release; the `Gateway` `main-gateway`
  redirects port 80 to HTTPS and terminates TLS on 443 with the wildcard
  certificate.
- `enablePrometheusMerge: false`: Prometheus scrapes Envoy directly on port 15090.

### TLS

cert-manager signs with an internal root CA (`ClusterIssuer internal-ca`). The CA
is kept in SOPS and created by Ansible, so it survives a rebuild and the copy
trusted on the control machine stays valid. The `Certificate` `gateway-wildcard`
covers `dev.internal` and `*.dev.internal`. The public certificate is in
[ca/dev-root-ca.crt](ca/dev-root-ca.crt).

### Metrics and dashboards

Prometheus runs standalone, without Alertmanager, node exporter or
kube-state-metrics, with a 10 s scrape interval and 24 h retention. It scrapes
the Envoy sidecars and the gateway (Istio request metrics), cAdvisor (container
memory) and the Argo Rollouts controller.

| URL | What | Login |
|---|---|---|
| `argocd.dev.internal` | Argo CD | `admin`, password in `argocd-initial-admin-secret` |
| `rollouts.dev.internal` | Argo Rollouts dashboard | none (can promote and abort) |
| `prometheus.dev.internal` | Prometheus | none |
| `grafana.dev.internal` | Grafana: *Rollback* dashboard, Istio dashboards | anonymous viewer; `admin` from SOPS |
| `kiali.dev.internal` | Kiali mesh graph | anonymous, view-only |
| `app.dev.internal` | demo (canary) | |
| `bg.dev.internal`, `bg-preview.dev.internal` | demo-bg (active and preview) | |

Grafana's dashboards and data source are provisioned from Git, so it needs no
persistent volume.

## Release flow

A release is a commit to this repository that changes the pod template of an
application's Rollout. There are two kinds:

- **A code change** in the [demo](../../demo) repository: its CI workflow builds
  the image, pushes it to the registry and commits the new tag into
  `gitops/apps/demo/base/kustomization.yaml`.
- **A configuration change**, which is how the faults of the experiments are
  injected: the environment variables of the pod template are changed in
  `gitops/apps/<app>/base/release.yaml`. Every release, including a healthy one,
  sets its own `APP_VERSION`, so the pod template always changes. The variables
  are set in the pod template and not in a ConfigMap, because a changed
  ConfigMap does not change the pod template and would not start a release.

Argo CD applies the new Rollout, Argo Rollouts creates a new ReplicaSet and
moves traffic to it step by step, and the analyses decide from Prometheus whether
to continue. Argo CD ignores the routes of the VirtualService that Argo Rollouts
rewrites. When a release is aborted, Git still describes the faulty version;
reverting the commit brings back the stable version at once, because its
ReplicaSet is still the stable one.

## Detection mechanisms

| Mechanism | Release | Users exposed | Checks | AnalysisTemplate |
|---|---|---|---|---|
| Traffic mirroring | canary | 0 % | errors, latency | `mirror-health` |
| Baseline comparison | canary | 10 % | errors, latency, memory (relative) | `canary-vs-baseline` |
| Canary steps | canary | 10 %, then 50 % | errors, latency, memory | `canary-health` |
| Pre-promotion analysis | blue-green | 0 % | errors, latency | `preview-load` |
| Post-promotion analysis | blue-green | 100 % | errors, latency, memory | `bg-post-promotion` |
| Progress deadline | both | | pods never become Ready | (Rollout spec) |

The default canary release (strategy S4) is mirroring followed by the canary
steps; the default blue-green release (B3) has both analyses. The other
strategies are Kustomize components that remove or replace parts of the default
Rollout (see [experiments.md](experiments.md)).

### Common design of the checks

- **Absolute thresholds:** success rate at least 95 %, 95th percentile latency at
  most 300 ms, memory growth at most 0.05 MiB/s (3 MiB per minute).
- **One-minute windows:** every query reduces the last minute to one number (a
  ratio of request rates, a histogram quantile, or the `deriv()` slope of the
  container's working set).
- **Which proxy reports:** the canary steps and the baseline comparison use
  `reporter="source"`, the gateway's view, which labels each request with the
  Service it was routed to. Mirroring and both blue-green analyses use
  `reporter="destination"`, the new pods' own sidecar, selected by
  `rollouts_pod_template_hash`, because the gateway does not report mirrored
  copies and blue-green routes by Service selector only.
- **No data is not a pass:** the conditions of the mirroring, baseline and
  blue-green checks start with `len(result) > 0`, and every error ratio's
  numerator ends with `or vector(0)`. The first measurement waits 30 s, until
  Prometheus has at least two samples of the new version.
- **Failure limits:** most checks abort on the second failed measurement
  (`failureLimit: 1`). The memory checks and the mirrored success rate abort on
  the first one.

### Parameters

| Template | Interval | First measurement | Length | Thresholds |
|---|---|---|---|---|
| `mirror-health` | 20 s | 30 s | 3 measurements | success ≥ 0.95, p95 ≤ 300 ms |
| `canary-health` | 30 s | 30 s (memory 90 s) | until the release ends | success ≥ 0.95, p95 ≤ 300 ms, growth ≤ 0.05 MiB/s |
| `canary-vs-baseline` | 20 s | 30 s (memory 60 s) | experiment of 3 min | error delta ≤ 0.05, p95 delta ≤ 100 ms, growth delta ≤ 0.05 MiB/s |
| `preview-load` | 20 s | 30 s | 3 measurements, Job of 60 s | success ≥ 0.95, p95 ≤ 300 ms |
| `bg-post-promotion` | 20 s | 30 s (memory 90 s) | 6 measurements (memory 4) | success ≥ 0.95, p95 ≤ 300 ms, growth ≤ 0.05 MiB/s |

Notes on individual mechanisms:

- **Canary steps:** `setWeight: 10`, a 1-minute pause, `setWeight: 50`, a 1-minute
  pause, then promotion. `canary-health` runs in the background from the pause
  after the first weight step. The memory check starts at 90 s, after a new pod's
  start-up jump of about 8 MiB has left the window.
- **Mirroring:** the canary is scaled to one pod at weight 0, every
  `GET /api/work` is copied to it (the responses of the copies are discarded),
  and `mirror-health` blocks as a step. It cannot see a slow memory leak.
- **Baseline comparison:** an experiment step starts a fresh pod of the stable
  version next to a canary pod, each with 10 % of the traffic, and compares them.
  Both start at the same time, so start-up effects and node-wide slowness cancel
  out. Latency is compared as a difference, not a ratio, because at a few
  milliseconds a small change would be a large ratio.
- **Pre-promotion analysis:** no user reaches the preview before the switch, and
  blue-green has no traffic routing to mirror to it, so a Job inside the mesh
  sends the same requests at the same pace as the load generator for 60 s. The
  Job only generates load; the Prometheus checks decide. Its `istio-proxy` runs as
  a native sidecar, which stops when the load loop exits and lets the Job
  complete.
- **Post-promotion analysis:** runs while every user is on the new version. The
  old ReplicaSet is kept for 300 s (`scaleDownDelaySeconds`), longer than the
  analysis runs, so a rollback is a selector switch, not a cold start.
- **Progress deadline:** every Rollout has `progressDeadlineSeconds: 120` with
  `progressDeadlineAbort: true`, so a version whose pods never become Ready is
  aborted after two minutes (but see the
  [known issue](experiments.md#the-progress-deadline-that-did-not-fire)).

## Secrets

`ansible/inventories/dev/group_vars/all/secrets.sops.yml` is encrypted with SOPS
for the age recipient in [.sops.yaml](../.sops.yaml). The `community.sops` vars
plugin decrypts it when Ansible runs. Edit it with `sops <file>`. The age key is
kept outside the repository; without it nothing can be decrypted. No secret is
stored in plain text in Git.
