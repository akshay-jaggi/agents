# Agent specs

Project specs that define tasks for agents on the Harvard O2 slurm cluster.
Each spec is deliberately lean: it carries only the project-specific **Context**
and **Tasks**. All shared context is factored out so it never has to be
copy-pasted into a spec again.

## Where the shared context lives
Auto-applied on every run via `.cursor/rules/` (workspace root `~/.cursor`):
- `o2-cluster` - conda access (`module load conda/miniforge3`), shared paths, sbatch.
- `data-safety` - never overwrite h5/h5ad data; git repo + new branch before changes.
- `subagent-orchestration` - delegate to subagents, parallelize, `/compact`, document in `agent_assets/`.

Reusable skills (invoke by name):
- `new-o2-project` - scaffold a project (layout, git + remote, conda env, `paths.py`).
- `o2-analysis-workflow` - end-to-end methodology (setup -> research -> prototype -> generalize -> test -> slurm).
- `o2-slurm` - canonical CPU (`short`) and GPU slurm templates.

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
