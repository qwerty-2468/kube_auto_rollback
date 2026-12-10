# Experiments

The experiments of the thesis measure what each detection mechanism of the
platform catches, how fast, and at what cost. Nine strategies were each released
with seven versions of the demo application, one healthy and six faulty: 63
releases, run, observed and measured by the [trial runner](../tools/trial-runner).
Chapter 5 of the thesis presents and discusses the results in full; this page
summarises the setup and the data.

## Research questions

- **RQ1** Which detection mechanism catches which kind of fault, and how fast?
- **RQ2** What does each strategy cost, in users exposed to a faulty version and
  in the time and resources of a healthy release?
- **RQ3** How do absolute checks (fixed thresholds on the new version alone)
  compare with relative checks (the new version compared with a fresh copy of the
  old one)?
- **RQ4** Do combined mechanisms protect better than single ones, and at what cost?
- **RQ5** How does a blue-green release compare with the canary?

Only faults in the release itself are tested, not faults of the environment.

## Faults

Each fault is a setting of the [demo application](../../demo), read from
environment variables at start-up. CI builds a single healthy image, and the
trial runner starts a release by rewriting
`gitops/apps/<app>/base/release.yaml`. The settings are listed in
[matrix.toml](../tools/trial-runner/matrix.toml).

| ID | Fault | Setting | Kind |
|---|---|---|---|
| F0 | healthy version | none | control |
| F1 | 30 % of requests return HTTP 500 | `ERROR_RATE=30` | loud, fast |
| F2 | 2 % of requests return HTTP 500 | `ERROR_RATE=2` | below every threshold |
| F3 | every response delayed by 800 ms | `LATENCY_MS=800` | loud, fast |
| F4 | random delay of 0–1500 ms | `LATENCY_JITTER_MS=1500` | noisy tail latency |
| F5 | memory grows by 20 MiB per minute | `LEAK_MB_PER_MIN=20` | slow-burn |
| F6 | readiness probe always fails | `FAIL_READINESS=true` | start-up |

F2 is deliberately below the thresholds: the platform catches only the faults
that its configured thresholds can see.

## Strategies

Mechanisms: **M** traffic mirroring (`mirror-health`), **R** relative baseline
comparison (`canary-vs-baseline`), **C** canary steps (`canary-health`); for
blue-green, **pre** and **post** for the pre-promotion analysis on a load Job
(`preview-load`) and the post-promotion analysis (`bg-post-promotion`). The
progress deadline of 120 s is part of every strategy, including the controls.
The mechanisms are described in [architecture.md](architecture.md#detection-mechanisms).

| ID | Mechanisms | Meaning | Component |
|---|---|---|---|
| S0 | none | canary control: the new version gets all users at once | `s0-none` |
| S1 | C | canary alone | `s1-canary` |
| S2 | M | mirroring alone, then all users | `s2-mirror` |
| S3 | R | baseline comparison alone, then all users | `s3-experiment` |
| S4 | M + C | mirroring, then canary (default) | `s4-mirror-canary` |
| B0 | none | blue-green control: switch as soon as the new version is Ready | `b0-none` |
| B1 | post | post-promotion analysis alone | `b1-post` |
| B2 | pre | pre-promotion analysis on a load Job alone | `b2-pre` |
| B3 | pre + post | both (default) | `b3-pre-post` |

Each strategy is a Kustomize component under `gitops/apps/demo/components/` or
`gitops/apps/demo-bg/components/`, which removes or replaces the parts of the
default Rollout that the strategy does not use. The `components:` line of the
application's `overlays/dev/kustomization.yaml` selects exactly one of them.
Switching strategy changes only the Rollout's strategy, not its pod template, so
it does not start a release. The parameters of each mechanism are the same in
every strategy, so a difference between two strategies comes only from the
mechanisms that differ.

The strategies test every mechanism on its own and only those combinations whose
parts cover each other's gaps: mirroring cannot see a slow leak, which the
canary's memory check catches (S4, and B3 in the same pattern). The baseline
comparison checks the same quantities as the canary, so it is tested on its own;
each of its two pods receives 10 % of the traffic, the share of the canary's
first step.

## Setup

- One app is released at a time; the other stays idle on a healthy version.
- A load generator inside the cluster sends `GET /api/work` every 0.2 s through
  the ingress gateway, about 5 requests per second, the same in every run.
- Prometheus scrapes every 10 s and the checks evaluate every 20–30 s, so every
  reported time is accurate to about 10–20 s.
- One run per cell. Most outcomes follow from how the checks are built
  (thresholds, windows, step order) and are expected to repeat.

## Running the experiments

```sh
cd tools/trial-runner
./run.py show                                 # the parsed matrix.toml
./run.py trial --strategy s1 --fault f1       # one cell
./run.py matrix                               # every cell not yet in results/trials.csv
```

For every trial the runner checks that the application is Healthy, switches the
strategy if needed, commits the fault settings, follows the release every 2 s
until it is promoted or aborted, measures it, and commits the healthy reset
version. Every step that changes the cluster is a Git commit, so every trial can
be traced to the commits that defined it. Details, and the definition of every
measurement, are in the [trial runner's README](../tools/trial-runner/README.md).

## Results

The data is in [tools/trial-runner/results](../tools/trial-runner/results):
`trials.csv` has one row per trial, and `timelines/<run-id>.json` holds every
recorded state change of the trial, its measurements and the raw Prometheus
counts. The tables below are computed from `trials.csv`.

### What caught each fault

pass: the healthy version was promoted; missed: a faulty version was promoted;
hang: the release was not stopped (see below); deadline: stopped by the progress
deadline. Otherwise the mechanism and the metric that caught the fault.

| | F0 | F1 | F2 | F3 | F4 | F5 | F6 |
|---|---|---|---|---|---|---|---|
| S0 | pass | missed | missed | missed | missed | missed | deadline |
| S1 | pass | C: success-rate | missed | C: latency-p95 | C: latency-p95 | C: memory-growth | hang |
| S2 | pass | M: mirror-success-rate | missed | M: mirror-latency-p95 | M: mirror-latency-p95 | missed | hang |
| S3 | pass | R: error-delta | missed | R: latency-delta | R: latency-delta | R: memory-delta | deadline |
| S4 | pass | M: mirror-success-rate | missed | M: mirror-latency-p95 | M: mirror-latency-p95 | C: memory-growth | hang |
| B0 | pass | missed | missed | missed | missed | missed | deadline |
| B1 | pass | post: success-rate | missed | post: latency-p95 | post: latency-p95 | post: memory-growth | hang |
| B2 | pass | pre: preview-success-rate | missed | pre: preview-latency-p95 | pre: preview-latency-p95 | missed | hang |
| B3 | pass | pre: preview-success-rate | missed | pre: preview-latency-p95 | pre: preview-latency-p95 | post: memory-growth | hang |

### Time to detect

Seconds from the first request of any kind to the new version (a mirrored copy,
a Job request or a user request) until the failing measurement; –: not detected.

| | F1 | F3 | F4 | F5 |
|---|---|---|---|---|
| S1 | 59 | 56 | 58 | 87 |
| S2 | 27 | 47 | 48 | – |
| S3 | 71 | 47 | 48 | 57 |
| S4 | 30 | 48 | 48 | 167 |
| B1 | 49 | 47 | 48 | 88 |
| B2 | 28 | 48 | 47 | – |
| B3 | 28 | 49 | 46 | 162 |

After detection, every user was back on the stable version within 8 s.

### User requests affected

Affected (an error, or slower than 500 ms) out of all user requests that reached
the faulty version. For a promoted fault the count ends 30 s after the promotion,
after which the fault stays with every user.

| | F1 | F2 | F3 | F4 | F5 |
|---|---|---|---|---|---|
| S0 | 45 / 127 | 1 / 113 | 21 / 24 | 16 / 23 | 0 / 96 |
| S1 | 10 / 34 | 4 / 251 | 19 / 19 | 15 / 18 | 0 / 67 |
| S2 | 0 / 0 | 1 / 125 | 0 / 0 | 0 / 0 | 0 / 162 |
| S3 | 9 / 29 | 3 / 191 | 14 / 14 | 10 / 16 | 0 / 28 |
| S4 | 0 / 0 | 6 / 287 | 0 / 0 | 0 / 0 | 0 / 119 |
| B0 | 33 / 116 | 1 / 129 | 25 / 30 | 17 / 30 | 0 / 101 |
| B1 | 67 / 207 | 18 / 731 | 48 / 48 | 32 / 53 | 0 / 371 |
| B2 | 0 / 0 | 2 / 124 | 0 / 0 | 0 / 0 | 0 / 126 |
| B3 | 0 / 0 | 12 / 752 | 0 / 0 | 0 / 0 | 0 / 374 |

A leak harms no request within the window: it only becomes a problem when the
pod runs out of memory, which is why it is caught by a memory check and not by
the request metrics.

### Cost of a healthy release (F0)

| | S0 | S1 | S2 | S3 | S4 | B0 | B1 | B2 | B3 |
|---|---|---|---|---|---|---|---|---|---|
| time to promotion (s) | 11 | 137 | 94 | 215 | 216 | 18 | 168 | 95 | 249 |
| pod-seconds | 14 | 137 | 111 | 442 | 250 | 17 | 168 | 95 | 252 |

Pod-seconds are the summed lifetime of the pods created during the trial
(`trial_pod_minutes` × 60 in the CSV).

### Main findings

- No false alarms: all nine healthy releases were promoted.
- The checks that run before any user sees the new version (mirroring, the load
  Job) kept every loud fault (F1, F3, F4) away from the users entirely, but
  missed the memory leak, which only the checks under real traffic caught.
- The baseline comparison caught every metric fault with the fewest users
  exposed of the checks under real traffic, at the highest resource cost of a
  healthy release (two extra pods for three minutes).
- Combining complementary mechanisms (S4, B3) gave the best protection, at the
  cost of a slower healthy release.
- F2, below every threshold, was promoted by every strategy.

## Validation of the metrics

[tools/metric-check](../tools/metric-check) tests, separately from the releases,
that Prometheus reports the injected faults as they are configured. It runs F0–F5
side by side in a temporary namespace, sends them traffic for five minutes, and
compares the configured value, what the client and the application observed, and
what the queries of the analysis templates return. The result used in the thesis
is [tools/metric-check/results](../tools/metric-check/results). Error rates and
memory growth are reported correctly; latency is overestimated, because
`histogram_quantile` interpolates within Istio's histogram buckets, which changed
no result at the tested faults.

## The progress deadline that did not fire

F6 should have been aborted by the progress deadline after 120 s in every
strategy. It was aborted only under S0 (120 s), S3 (121 s) and B0 (225 s). Under
the other six strategies the release stayed `Progressing` until the runner's
timeout, without harming any user but also without telling anyone.

The cause is a stale `scale-down-deadline` annotation on an old, empty
ReplicaSet. The controller adds it when it aborts a release, and skips the
progress-deadline check while any old ReplicaSet carries it, even an expired one
([argo-rollouts#4971](https://github.com/argoproj/argo-rollouts/issues/4971)). An
ordinary GitOps rollback after an abort leaves exactly such a ReplicaSet behind.
The runs in
[results/hang-confirmation](../tools/trial-runner/results/hang-confirmation)
reproduce the hang with the annotation present and show the deadline firing, after
120.6 s, once it is removed. They were recorded before the final matrix, with an
earlier set of strategies (the log's `s7` was mirroring, baseline comparison and
canary together).

The progress deadline therefore cannot be the only protection against a version
that does not start. An alert on releases that stay `Progressing` too long is
needed, and the stale annotation can be removed once the scale-down delay of an
aborted release has passed:

```sh
kubectl annotate rs <name> scale-down-deadline-
```
