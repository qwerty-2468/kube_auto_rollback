# demo: the test application

A small HTTP service used to test automated rollback on the
[rollback-platform](../rollback-platform). It reads its fault settings from
environment variables at start-up, so a faulty release is the same healthy image
with some of these variables changed in the pod template. Argo Rollouts starts a
new release on any change of the pod template, so a changed variable goes through
exactly the same steps and checks as a new image would.

This repository holds the application, its Dockerfile and its CI workflow. The
manifests that deploy it, and the faults used in the experiments, are in the
platform repository (`gitops/apps/demo` and `gitops/apps/demo-bg`).

## Endpoints

| Path | Answer |
|---|---|
| `GET /api/work` | `{"version", "ok", "delay_ms", "result"}`; the only path the faults apply to |
| `GET /health` | readiness probe: 200, or 503 with `FAIL_READINESS=true` |
| `GET /stats` | the configuration, request and error counters, and the leaked memory |
| `GET /metrics` | the application's own request counters in Prometheus format (the platform uses Istio's metrics instead) |
| `GET /` | a page that shows the version and calls `/api/work` every second |

## Settings

| Variable | Effect |
|---|---|
| `ERROR_RATE` | percentage of `/api/work` requests answered with HTTP 500 |
| `LATENCY_MS` | fixed delay added to every `/api/work` request |
| `LATENCY_JITTER_MS` | extra random delay of 0 to N ms on every `/api/work` request |
| `LEAK_MB_PER_MIN` | memory allocated and never freed, in MiB per minute (in steps every 6 s) |
| `FAIL_READINESS` | `true`: `/health` returns 503, so the pod never becomes Ready |
| `APP_VERSION` | name of the release; every release sets its own, so the pod template always changes |
| `COLOR` | background colour of the page, set at build time from `release.env` |

The faults used in the experiments of the thesis:

| ID | Fault | Setting | Kind |
|---|---|---|---|
| F0 | healthy version | none | control |
| F1 | 30 % of requests return HTTP 500 | `ERROR_RATE=30` | loud, fast |
| F2 | 2 % of requests return HTTP 500 | `ERROR_RATE=2` | below every threshold |
| F3 | every response delayed by 800 ms | `LATENCY_MS=800` | loud, fast |
| F4 | random delay of 0–1500 ms | `LATENCY_JITTER_MS=1500` | noisy tail latency |
| F5 | memory grows by 20 MiB per minute | `LEAK_MB_PER_MIN=20` | slow-burn |
| F6 | readiness probe always fails | `FAIL_READINESS=true` | start-up |

Which check catches which fault, and how fast, is described in the platform's
[experiments documentation](../rollback-platform/docs/experiments.md).

## Run locally

```sh
ERROR_RATE=30 LATENCY_MS=200 python3 app.py
curl localhost:8080/api/work
curl localhost:8080/stats
```

Python 3.12, standard library only.

## CI

On every push to `main` (except Markdown changes), the Gitea Actions workflow in
[.gitea/workflows/ci.yaml](.gitea/workflows/ci.yaml):

1. builds the image with the tag `<APP_VERSION>-<commit>-<run number>`, where
   `APP_VERSION` comes from [release.env](release.env);
2. pushes it to the Gitea container registry;
3. clones the platform repository, writes the new tag into
   `gitops/apps/demo/base/kustomization.yaml`, and commits and pushes the change.

Argo CD then applies the new Rollout and the canary release starts. The blue-green
copy of the application (`demo-bg`) is not updated by CI, so that a code release
never runs a canary and a blue-green release on the same node at the same time.

The workflow needs a repository secret `REGISTRY_TOKEN`: a Gitea access token
with `write:package` (to push the image) and `write:repository` (to push to the
platform repository). The runner is an `act_runner` with Docker and the label
`ubuntu-latest`. The image is public in the registry, and k3s pulls it over plain
HTTP (`registries_config_yaml` in the platform's inventory).

## Licence

[MIT](LICENSE)
