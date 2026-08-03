# <Project name>

<!--
Shared O2 context (conda access, shared paths, sbatch, h5 safety, git branching,
subagent orchestration + agent_assets) is auto-applied via .cursor/rules and does
NOT need to be repeated here. For scaffolding a new project use the
`new-o2-project` skill; for the end-to-end analysis workflow use
`o2-analysis-workflow`; for slurm scripts use `o2-slurm`. Keep this file to the
project-specific Context and Tasks only.
-->

## Project
- Repo: `/home/akj290/code/<project>`
- Data: `<path to input data>`
- Output: `<path to output data, if different>`
- Example: mouse `<AJxxx>`, date `<yymmdd>`, session `<session_n>`

## Context
<One paragraph describing the experiment, data layout, and any project-specific
quirks an agent must know.>

## Tasks
1. <First task>
2. <Second task>
