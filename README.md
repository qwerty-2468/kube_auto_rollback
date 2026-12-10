# Automated rollback for progressive delivery in Kubernetes

The code, the data and the LaTeX source of the BSc thesis *Design and evaluation of
an automated rollback mechanism for progressive delivery in Kubernetes* (Budapest
University of Technology and Economics, Faculty of Electrical Engineering and
Informatics, 2026).

The thesis designs a GitOps-based Kubernetes platform that detects a faulty
release from Prometheus metrics and rolls it back without human intervention,
and evaluates five detection mechanisms (traffic mirroring, canary steps, a
relative baseline comparison, and blue-green pre- and post-promotion analysis)
in 63 automated releases with six kinds of injected faults.

| Directory | Contents |
|---|---|
| [rollback-platform](rollback-platform) | the platform: Ansible bootstrap, Argo CD applications, the canary and blue-green Rollouts with their analyses, the trial runner and the experiment data |
| [demo](demo) | the test application, whose faults are set by environment variables, with its Dockerfile and CI workflow |
| [DiplomatervSablon_LaTeX_v1.1.2](DiplomatervSablon_LaTeX_v1.1.2) | the LaTeX source of the thesis, based on the BME VIK thesis template, and the [PDF](DiplomatervSablon_LaTeX_v1.1.2/vizhanyo_miklos_thesis.pdf) |

Start with the [platform's README](rollback-platform/README.md). The experiments
and their results are summarised in
[rollback-platform/docs/experiments.md](rollback-platform/docs/experiments.md).

The two code directories were developed as separate repositories on a private
Gitea server and are copied here; their CI workflow and Git URLs therefore point
at that server (see "Adapting it to your own environment" in the platform's
README).

## Licence

The code in `rollback-platform` and `demo` is released under the MIT licence (see
the `LICENSE` file in each). The text of the thesis is not covered by it.
