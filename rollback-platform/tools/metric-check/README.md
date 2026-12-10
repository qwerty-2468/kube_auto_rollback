# Metric check

Checks that Prometheus reports the injected faults as they are configured, the
assumption that every analysis and every measurement of the experiments rests on.
It runs separately from the releases.

```sh
cd tools/metric-check
./check.py              # 5 minutes of traffic, then deletes the namespace
./check.py --minutes 10 --keep
```

[manifest.yaml](manifest.yaml) creates the namespace `metric-check` (not managed
by Argo CD) with one pod per fault F0–F5, built from the same image and with the
same sidecar as in the platform, and a client pod that sends about two requests
per second to each of them. After a warm-up of 75 s, each fault is seen in three
ways:

- **configured:** the environment variable, from `../trial-runner/matrix.toml`;
- **observed:** the status code and response time of every request as logged by
  the client, and the leaked memory from the application's `/stats`, all
  independent of Prometheus;
- **Prometheus:** the queries of the analysis templates, evaluated every 20 s
  over the last minute, as an AnalysisRun evaluates them.

The script prints a summary and writes `results/<time>.json`. The run used in the
thesis (section 5.3.4) is in [results](results).
