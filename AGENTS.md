# AGENTS.md

## Shared workflow dependency

- This paper repository is the primary context. Read
  `.agent/shared/AGENTS.shared.md`; the scientific and manuscript rules below
  override shared workflow defaults.
- The reusable core is pinned as the `.agent/shared` Git submodule. Route work
  with `tools/agentctl route "<task>"`; shared skills are canonical under
  `.agent/shared/skills/`, and the paper-local `takeme` skill remains under
  `agent_local/skills/`.
- Do not inspect sibling paper repositories unless John explicitly requests it
  or `research-dependencies.yml` declares the exact pinned source needed.

## Scope

This repository contains only the LaTeX theory manuscript *Apparent
non-associative plasticity from true deformation and distension*, its
bibliography, and manuscript-development instructions and skills. Do not add
simulation code, validation decks, implementation papers, generated outputs,
or unrelated research artifacts.

## Portable agent environment

- Treat this file as the universal agent entry point.
- At the first relevant query, run `tools/agentctl route "<query>"` and use the
  smallest applicable profile and skill set.
- Resolve operational paths from the repository root. Keep generated state
  under ignored runtime locations and commit only authoritative manuscript,
  bibliography, instructions, skills, and intentional reference material.

## Manuscript workflow

- Read `VISION.md`, `main.tex`, and `references.bib` before interpreting or
  editing the manuscript. `main.tex` is the sole document root.
- Read `author_style_profile_2026-07-27.md` before every edit. Preserve the
  manuscript's notation, equation labels, and technical distinctions unless
  the user explicitly requests a change.
- Cite source locations as `file:line` when making claims about manuscript
  text, notation, assumptions, derivations, or references.
- If the user cites a rendered equation number, resolve it through
  `build/main.aux`. Rebuild from `main.tex` if the build artifacts are stale.
- For a notation or derivation change, trace its effects through definitions,
  chain-rule terms, constitutive restrictions, and downstream prose.
- Do not edit text between `% AGENT-LOCK-BEGIN` and `% AGENT-LOCK-END` unless
  the user explicitly authorizes that edit.
- Number and label every displayed equation or identity introduced by an agent.
  Use `align` for multi-step equalities; do not introduce chained equalities on
  one numbered line.
- Treat displays as grammatical parts of their surrounding sentences and
  punctuate them accordingly. Do not use manual delimiter sizing commands.

## Builds and bibliography

- Run manuscript builds through the repository-local
  `latex-workshop-recompile` skill after every edit to `main.tex` or
  `references.bib`.
- During the current revision, update the marked-up comparison after every
  manuscript edit. Run `python3 tools/build-revision.py` to build the current
  manuscript, reviewer response, and comparison in `build/`.
- The editable reviewer response is `revisions/point-by-point-response.tex`.
  Check its manuscript locations and claims as the revision evolves.
- Direct all LaTeX output to `build/`. Confirm that no generated artifacts are
  left at the repository root.
- Before changing citation-backed text or bibliography data, verify the cited
  source with the applicable manuscript research skill.

## Editing discipline

- Keep edits narrow and preserve unrelated worktree changes unless the user
  explicitly asks to remove them.
- Use focused source inspection before broad rewrites. Do not introduce helper
  notation without explicit user approval when the existing primitive variables
  state the result clearly.
- Write for readers versed in continuum mechanics and plasticity. State the
  physical role of a result positively and avoid drafting-history commentary.

<!-- shared-research-workflow:start -->
## Shared research workflow

Read this repository's `AGENTS.md` and `.agent/shared/AGENTS.shared.md`.
Local scientific scope, source authority, author decisions and acceptance rules
remain controlling. Shared skills are canonical in `.agent/shared/skills/`;
project-specific skills remain in `agent_local/skills/`. OpenCode loads both in
place through `opencode.json`; no copies are made.
Route substantive work with `python3 .agent/shared/tools/agentctl route "<task>"`.
Use the four conditional collaboration checkpoints in `AGENTS.shared.md` when
resuming, applying author corrections, diagnosing numerics or repeating reviews.
After cloning and initializing the pinned submodule, run
`python3 .agent/shared/tools/sync_agent_workflows.py`; use `--check` to audit.
Installation does not authorize manuscript edits, simulations or publication.
<!-- shared-research-workflow:end -->

## Compute: use Slurm

All heavy research compute goes through Slurm; read `~/projects/research/COMPUTE.md` in full
before running anything. Heavy means more than 2 cores, more than ~2 GB, or longer than ~5 min
(MOOSE runs, sweeps, convergence studies, MPI, large Python, `make -j` builds). Submit it with
`sbatch` or `srun` and always give `-J`, `-c`/`-n`, `--mem` (past `sacct` MaxRSS + 25%), `-t` and
`-o` (with `%j`). Never use `nohup`, `&`, `setsid`, `systemd-run`, `tmux` or chain/poll-launch
scripts: use job arrays with `%N` for sweeps and `--dependency` for chains. Never size work to
`nproc`; Krige keeps 2 cores and 28 GB reserved for the harnesses. Krige builds are arm64.
Do not submit jobs until a "compute resumed" notice follows the Krige UID maintenance.
