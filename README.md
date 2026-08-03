# Agent specs

Project specs that define tasks for agents on the Harvard O2 slurm cluster.
Each spec is deliberately lean: it carries only the project-specific **Context**
and **Tasks**. All shared context is factored out so it never has to be
copy-pasted into a spec again.

## Where the shared context lives
The always-applied rules and reusable skills (O2/conda access, data + git
safety, subagent orchestration, project scaffolding, the end-to-end analysis
workflow, and slurm templates) live in the
[`o2-cursor-toolkit`](https://github.com/akshay-jaggi/o2-cursor-toolkit) repo,
not here. Install it once (see that repo's README) and it auto-applies to
every project on this cluster, including the ones these specs describe.

## Writing a new spec
Copy [_TEMPLATE.md](_TEMPLATE.md) and fill in Project / Context / Tasks. Do not
restate the environment, safety, orchestration, or slurm boilerplate.

## Specs
- [agent_suite2p.md](agent_suite2p.md) - suite2p axon/soma source extraction + custom classifier.
- [agent_cnmf.md](agent_cnmf.md) - CaImAn CNMF source extraction (seeded vs unseeded).
- [agent_glm.md](agent_glm.md) - NEMOS GLM fitting with cross-validated group lasso.
- [agent_imaging.md](agent_imaging.md) - EFE maze anndata analysis notebooks.
- [agent_imaging_cleanup.md](agent_imaging_cleanup.md) - refactor notebooks into reusable functions.
- [agent_debugging.md](agent_debugging.md) - debug the anndata preprocessing load step.
- [agent_deepethogram.md](agent_deepethogram.md) - compute DeepEthogram accuracy/F1 for a benchmark request.
- [agent_facemap.md](agent_facemap.md) - FaceMap + Face Rhythm on mouse-face videos, with profiling.
- [agent_genetics.md](agent_genetics.md) - ABC atlas neuromodulator receptor / GPCR expression matrices.
