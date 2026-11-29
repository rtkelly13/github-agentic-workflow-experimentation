# AGENTS.md

A lab for gh-aw (GitHub Agentic Workflows) cost and behaviour experiments. Read
[README.md](README.md) for the layout and [experiments/README.md](experiments/README.md)
for the experiment loop, how cost is measured and the standing config.

## Commands

| Task | Command |
|---|---|
| Compile a workflow | `gh aw compile <stem>` in a real terminal (it hangs without a TTY) |
| Run a workflow once | `gh workflow run <stem>.lock.yml` |
| Read a run's cost | the run's job-summary page, or `usage/agent_usage.json` in its artifacts |

## Rules

- Runs bill the owner's personal Copilot quota. Do not trigger a workflow unless the
  owner asked for that run.
- One experiment is one commit that changes one lever. The commit message records
  the run id and the measured AIC, and the finding goes in the workflow's cost log
  (`experiments/<stem>-cost.md`).
- Edit the `.md` source, never the generated `.lock.yml`; commit both together.
- Keep the standing config in `experiments/README.md` true: change it only when an
  experiment's result changes it.
