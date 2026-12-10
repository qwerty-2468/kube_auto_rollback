# rollback-platform

A Kubernetes platform on which a faulty release is detected from live traffic
metrics and rolled back without human intervention, together with the tools used
to evaluate it. It is the platform of the BSc thesis *Design and evaluation of an
automated rollback mechanism for progressive delivery in Kubernetes* (Budapest
University of Technology and Economics, 2026).

- **GitOps:** the whole cluster, including the version of every application, is
  described in this repository and applied by Argo CD. A release is a commit, and
  reverting a release is reverting that commit.
- **Progressive delivery:** Argo Rollouts releases the demo application as a
  canary or as a blue-green deployment, steers its traffic through Istio, and
  aborts the release when an analysis fails.
- **Detection:** the analyses query Prometheus for the error rate, the 95th
  percentile latency and the memory growth of the new version. Five mechanisms
  are available and can be switched on and off independently: traffic
  mirroring, canary steps and a relative baseline comparison for the canary, and
  a pre- and a post-promotion analysis for blue-green.
- **Evaluation:** a trial runner releases seven versions of the demo application
  (one healthy, six faulty) under nine strategies and measures what each
  mechanism catches, how fast, and how many users it exposes.

```
commit to this repository (new image tag, or new fault settings)
  -> Argo CD applies the new Rollout
  -> Argo Rollouts: mirroring (0 % of users) -> canary 10 % -> 50 % -> 100 %
       the AnalysisTemplates query Prometheus (Istio and container metrics)
       any check failing -> the release is aborted, all traffic back to stable
```

The application under test is in the sibling repository [demo](../demo).

## Components

| Concern | Component |
|---|---|
| Kubernetes | k3s, single node |
| Provisioning | Ansible (k3s, secrets, Argo CD) |
| GitOps | Argo CD, app of apps with sync waves |
| Progressive delivery | Argo Rollouts |
| Service mesh and ingress | Istio (sidecar mode), its ingress gateway is the only ingress |
| TLS | cert-manager with an internal CA |
| Metrics | Prometheus (Envoy and cAdvisor metrics) |
| Dashboards | Grafana, Kiali, Argo Rollouts dashboard |
| Secrets | SOPS with an age key |
| Git, registry, CI | Gitea with its container registry and Gitea Actions, on a separate host |

Versions and the details of each component are in
[docs/architecture.md](docs/architecture.md).

## Repository layout

```
ansible/                       bootstrap layer
  site.yml                     runs the two playbooks in order
  playbooks/01-k3s.yml         k3s on the VM
  playbooks/02-bootstrap.yml   secrets, Argo CD, root Application
  inventories/dev/             hosts, variables, SOPS-encrypted secrets
  roles/argocd_bootstrap/
gitops/                        GitOps layer, applied by Argo CD
  clusters/dev/                one Argo CD Application per component
  platform/                    Helm values and manifests of the platform
  apps/demo/                   canary Rollout, analyses, strategies s0-s4
  apps/demo-bg/                blue-green Rollout, load Job, analyses, strategies b0-b3
tools/
  trial-runner/                runs, observes and measures the experiments
  metric-check/                checks that Prometheus reports the faults as configured
docs/                          architecture, experiments, DNS and CA
```

## Building the platform

The platform runs on one Ubuntu 24.04 VM (8 GB RAM, 4 CPUs) for the cluster and a
second host for Gitea, its registry and the CI runner. Both are reached over a
VPN, which also serves the DNS names under `*.dev.internal`.

Control machine prerequisites: ansible-core 2.15 or newer, `kubectl`, `helm`,
`sops`, `age`, and the Python `kubernetes` package in Ansible's Python.

```sh
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventories/dev/hosts.yml site.yml
kubectl --context k3s-dev -n argocd get applications
```

Ansible installs k3s, creates the secrets that come from SOPS, installs Argo CD
and applies the root Application for `gitops/clusters/dev/`. From then on Argo CD
installs everything else, in sync waves. Then set up DNS and trust the CA as
described in [docs/dns.md](docs/dns.md).

### Adapting it to your own environment

The repository is written for the hosts of the thesis. To build it elsewhere,
change the following:

| What | Where |
|---|---|
| The cluster host and SSH key | `ansible/inventories/dev/hosts.yml`, `group_vars/all/main.yml` |
| The Git URL that Argo CD pulls | `gitops_repo_url` in `group_vars/all/main.yml` and `repoURL` in every file of `gitops/clusters/dev/` |
| The registry and the image | `registries_config_yaml` in `group_vars/all/main.yml`, `images` in `gitops/apps/*/base/kustomization.yaml` |
| The domain (`dev.internal`) | the `overlays/dev` and `values-dev.yaml` files under `gitops/`, and `prometheus` in `tools/trial-runner/matrix.toml` |
| The secrets | a new age key, its recipient in `.sops.yaml`, and a new `secrets.sops.yml` |

`secrets.sops.yml` holds `k3s_token`, `internal_root_ca_crt`,
`internal_root_ca_key`, `grafana_admin_password` and `kiali_signing_key`. Create
the CA with any tool (for example `openssl`), put its certificate into
`docs/ca/`, and encrypt the file with `sops`. The age key itself never goes into
the repository.

## Trying a rollback by hand

Change a fault setting of the demo application in
`gitops/apps/demo/base/release.yaml`, for example `ERROR_RATE` to `"30"` and
`APP_VERSION` to a new name, then commit and push. Watch the release:

```sh
kubectl argo rollouts --context k3s-dev -n demo get rollout demo --watch
```

Under the default strategy (mirroring, then the canary steps), the mirrored
copies fail `mirror-success-rate` and the release is aborted before any user is
routed to the new version. Git still describes the faulty version, so the Rollout
stays `Degraded` until the commit is reverted; the revert brings back the stable
version at once, without going through the steps again.

The user interfaces are at `https://argocd.dev.internal`,
`https://rollouts.dev.internal`, `https://grafana.dev.internal` (the *Rollback*
dashboard), `https://kiali.dev.internal` and `https://prometheus.dev.internal`.

## Experiments

The strategies, the faults, the trial runner and the results are described in
[docs/experiments.md](docs/experiments.md). The raw data of the thesis is in
[tools/trial-runner/results](tools/trial-runner/results).

## Known issue

A stale `scale-down-deadline` annotation on an old ReplicaSet switches off the
progress deadline of the Rollout ([argo-rollouts#4971](https://github.com/argoproj/argo-rollouts/issues/4971)).
A version that never becomes Ready then leaves the release `Progressing` forever
instead of aborting it. In the experiments this happened in six of the nine
strategies; see [docs/experiments.md](docs/experiments.md#the-progress-deadline-that-did-not-fire).

## Licence

[MIT](LICENSE)
