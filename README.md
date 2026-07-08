# github-agentic-workflow-experimentation

A personal lab for experimenting with [gh-aw](https://github.com/github/gh-aw)
(GitHub Agentic Workflows): measuring and driving down the AI-Credit (AIC) cost
of agentic workflows, and probing engine/harness behaviour.

## Billing note

Agent runs in this repo bill Copilot inference against my **personal Copilot
quota** — a personal repo has no organisation billing path. Experiments here are
deliberately low-volume (a handful of runs, ~sub-cent to a few cents each).

## Layout

- `.github/workflows/` — experiment workflows: `.md` source plus the compiled
  `.lock.yml` committed alongside it.
- `experiments/` — the experimentation framework and per-experiment logs. Start
  at [`experiments/README.md`](experiments/README.md): the run loop, how to
  measure AIC, the standing config, and the experiment backlog. The commit
  history is the experiment log.

## Status

Paused — personal Copilot balance exhausted 2026-07-08; runs here bill personal
quota. Resumes at the credit reset (~end of August 2026). See
[`experiments/README.md`](experiments/README.md) for details.

## Compiling

`gh aw compile <stem>` resolves container image digests on a step that hangs
without a TTY, so compiles are run locally in a real terminal and the resulting
`.lock.yml` is committed next to its `.md`.
