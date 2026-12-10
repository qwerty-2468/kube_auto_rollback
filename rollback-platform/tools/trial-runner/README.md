# Trial runner

Runs, observes and measures the releases of the strategy × fault matrix described
in [docs/experiments.md](../../docs/experiments.md). Python 3.11 or newer,
standard library only (`subprocess` for `kubectl` and `git`, `urllib` for the
Prometheus HTTP API).

It runs on the control machine and needs:
- the kube context `k3s-dev`,
- `https://prometheus.dev.internal`, trusted through `docs/ca/dev-root-ca.crt`
  (Python does not use the macOS keychain, so the CA is given explicitly),
- push access to this repository, because every change is a commit.

## Usage

```sh
cd tools/trial-runner
./run.py show                                      # the parsed matrix.toml
./run.py snapshot --app demo                       # what the observer sees right now
./run.py trial --strategy s1 --fault f1 --rep 2    # one cell: trigger, follow, measure, reset
./run.py matrix                                    # every cell not yet in results/trials.csv
./run.py observe --app demo-bg --strategy b2 --fault f1 --rep 1
#   waits up to 10 minutes for a release started by hand, then follows and measures it
./run.py measure results/timelines/<run-id>.json   # measure a saved timeline again (within 24 h)
```

[matrix.toml](matrix.toml) lists the cluster settings, the two applications, the
environment variables of the healthy reset version and of each fault, and the
cells of the matrix. `matrix` skips the runs already in the CSV, so an interrupted
matrix can be restarted.

## How a trial runs

Argo CD reverts any change made to the cluster directly, so the runner changes the
platform through Git, as a developer would.

1. **Preconditions:** the application must be Healthy on its reset version;
   otherwise the runner resets it first.
2. **Strategy:** if the strategy differs from the current one, the runner edits the
   `components:` line of the application's dev overlay, commits, pushes, asks
   Argo CD to refresh, and waits until Argo CD reports the commit as synced.
3. **Trigger:** once the observer has recorded the initial state, the runner
   commits the environment variables of the fault into the application's
   `base/release.yaml`. This commit starts the release.
4. **Observation:** the runner follows the release every 2 s until it is
   promoted, or aborted and no user traffic has reached the new version for 10 s.
   If neither happens within 20 minutes (4 minutes for F6), it records a timeout
   and aborts the release itself.
5. **Measurement:** after waiting for Prometheus to scrape the last requests, it
   computes the measurements from the timeline and from Prometheus, and saves them.
6. **Reset:** it commits the healthy reset version, released under the control
   strategy (S0 or B0) to take seconds instead of minutes, then waits 60 s so that
   the one-minute rate windows of the next trial do not overlap this one.

The runner rebases before every push, because the demo application's CI also
commits to `main`, and it retries for a short while when the VPN drops.

## Modules

| Module | Job |
|---|---|
| `trial/config.py` | reads `matrix.toml`: cluster, applications, reset and fault settings, cells |
| `trial/gitops.py` | the only way the runner changes the cluster: rewrite `release.yaml` or the strategy component, commit, push, refresh Argo CD |
| `trial/kube.py` | one `kubectl get rollout,analysisrun,experiment,virtualservice,service,pod -o json` per poll |
| `trial/prom.py` | Prometheus instant queries |
| `trial/observe.py` | reduces each poll to a snapshot and keeps it only when it changed, giving the timeline |
| `trial/measure.py` | timeline + Prometheus → the measurements |
| `trial/results.py` | the JSON file per run, the CSV row, the list of runs already done |
| `trial/runner.py` | one trial, and the matrix |

### Snapshot

- **Rollout:** phase, abort flag, step, current and stable pod-template hash.
- **Where the users go:** for the canary, the weights of the VirtualService's
  `primary` route and any mirror; for blue-green, the hash that the active Service
  selects (the Service itself, not the Rollout's status, because the Service is
  what routes the users).
- **The new version's AnalysisRuns and Experiments**, matched by the name prefix
  `<rollout>-<hash>-`, with the phase and failure count of each metric.
- **The application's pods**, including the experiment's pods.

## Measurements

| CSV column | Definition |
|---|---|
| `outcome` | `promoted` when stable is the new hash and the Rollout is Healthy; `aborted` when the abort flag is set or the Rollout is Degraded; `timeout` if the release did not end by itself |
| `caught_by` | `<run type>/<metric>` of the failing measurement that finished first; `progress-deadline`, or `Experiment/progress-deadline` if an experiment's pods timed out |
| `ttd_s` | time to detect: from the first request of any kind to the new version (a mirrored copy, a Job request or a user request) until the `finishedAt` of the failing measurement, converted from cluster time with the measured clock skew |
| `detect_from_start_s` | the same, from the start of the release (the only option for F6, which never receives a request) |
| `ttr_s` | time to recover: from detection until no user and no mirrored request reaches the new version |
| `max_exposure_pct`, `user_exposed_s` | the highest share of users routed to the new version (100 % once it is promoted), and for how long any were |
| `user_requests`, `user_5xx`, `user_slow` | requests the gateway sent to the new version, counted by its pods' sidecars and selected by the pod-template hash (so the canary weight and, after promotion, the stable Service both count), plus the experiment's canary pod through `demo-exp-canary`. Slow means over 500 ms, the first bucket boundary above the 300 ms threshold |
| `mirrored_*`, `load_*` | the mirrored copies received during mirroring, and the requests of the pre-promotion load Job, counted separately from the users |
| `release_duration_s` | for a promoted release: from the start until the promotion |
| `trial_pod_minutes` | the summed lifetime of the pods created during the trial (the thesis reports it in pod-seconds) |

The user window starts when mirroring ends and lasts until recovery, or for a
promoted release until 30 s after the promotion; a promoted fault then stays with
every user until someone acts.

**Request counts are exact.** PromQL's `increase()` extrapolates a counter to the
edges of the window and overcounts short bursts: in a validation run it reported
63 requests of a Job whose log showed exactly 50. The runner instead subtracts
the last value of each counter series before the window from its last value
within it, treating a missing series as zero, which gives exactly 50. The windows
end 30 s after the event that closes them, to include the last scrape.

## Results

Each trial writes:
- `results/timelines/<run-id>.json`: every state change of the release, the
  measurements and the raw Prometheus counts. This file is the record of the
  trial; Prometheus keeps only 24 hours, so a lost trial cannot be measured again.
- one row in `results/trials.csv`.

The repository holds the data of the thesis: the 63 trials of the matrix and the
runs in `results/hang-confirmation`. New results are ignored by Git (see
`.gitignore`), so they stay on the machine that ran them; back them up.
