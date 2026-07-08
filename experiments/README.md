# Experimentation framework

This directory is the standing framework for gh-aw cost/behaviour experiments in
this repo. It exists so that when personal Copilot credits are available, an
experiment can be run end-to-end without re-deriving the setup.

## Status / timing

- **Paused:** personal Copilot balance is exhausted as of **2026-07-08**. Agent
  runs here bill personal Copilot quota, so nothing can run until it resets.
- **Resumes:** at the personal Copilot billing-cycle reset, **~end of August 2026**.
  Check the exact date at `github.com/settings/billing` → Copilot usage.
- **Meanwhile:** active cost/behaviour work continues in the org sandbox
  (org-billed), not here. This repo holds the reusable framework and the backlog.

## The experiment loop

Each experiment is **one commit**. The commit message records the run id and the
measured AIC. The steps:

1. **Edit** a workflow `.md` in `.github/workflows/` — change exactly one lever
   (see "Standing config" below for what's fixed vs under study).
2. **Compile locally** (needs a TTY — `gh aw compile` hangs headless). Generate
   the recipe with the workspace CLI and run it in a real terminal:
   ```
   # from the workspace checkout:
   uv run workspace workflows compile-script \
     'C:\code\personal\github-agentic-workflow-experimentation\.github\workflows\<stem>.md' \
     --shell powershell --approve --out 'C:\code\workspace\temp\lab-compile.ps1'
   # then run C:\code\workspace\temp\lab-compile.ps1 in a real terminal
   ```
   Commit the regenerated `.lock.yml` next to its `.md`.
3. **Trigger** — `gh workflow run <stem>.lock.yml` (workflow_dispatch) for a quick
   green/cost read, or open a PR to exercise the full comment path.
4. **Measure** (see below), then **log** the result in the per-workflow cost file.

## Measuring cost

Ground truth for a single run, cheapest first:

1. **Run job-summary page** — gh-aw's "Parse token usage for step summary" step
   renders the AIC total + per-model table on the run page. No download.
2. **Usage artifacts** (for the turn-by-turn breakdown): download the run and read
   - `usage/agent/token_usage.jsonl` — one line per turn: `model`, `status`,
     `ai_credits_this_response`.
   - `usage/agent_usage.json` — `ai_credits` total + `primary_model`.
3. **Personal Copilot usage page** (`github.com/settings/billing` → Copilot) — the
   authoritative cross-run view of personal quota spend over time. (There is no
   org billing report here — this is a personal repo.)

## Standing config (carried findings — treat as fixed unless an experiment targets it)

- **Engine:** `copilot`.
- **Model:** no `model:` override. Under the copilot BYOK proxy the declared model
  is ignored (`availableModels=[]`); copilot's default is honoured and bills.
  Named cheap models are silently upgraded; aliases hard-error. Revisit only when
  **copilot-cli #3891** ships (declared model honoured under BYOK).
- **Turns:** no `max-turns`. A finite cap makes the copilot CLI 429 with "Maximum
  LLM invocations exceeded (N/N)" when its loop wants a terminal invocation — the
  work finishes but the job goes RED. Raising the cap only moves the error to
  (N+1/N+1) and bills another turn. Cost is bounded by the firewall's
  `maxAiCredits` ceiling instead.
- **Cost shape:** the large uncached ambient-context floor (~20K tokens: gh-aw
  scaffolding + safe-output instructions) is billed **once**; later turns hit
  cache, so extra turns are near-free. Optimise the floor, not the turn count.
- **Billing:** built-in `GITHUB_TOKEN` + `copilot-requests: write` (no PAT secret).
- **Retries:** default harness policy. Do **not** widen `GH_AW_HARNESS_*` — against
  a deterministic failure, more retries just burn to the 20-min step timeout and
  can lose the output.

## Backlog

Ordered queue; each is a single-lever change with a hypothesis to confirm/refute.

| # | Experiment | Lever | Hypothesis |
|---|-----------|-------|-----------|
| 1 | Baseline | `pr-checks-summary` as seeded (no model, no max-turns) | Agent job GREEN; one summary costs ~8–10 AIC. Establishes the reference. |
| 2 | Trim the ambient floor | Shorten the prompt + safe-output instructions | The ~20K uncached floor drops, cutting the dominant cost component. |
| 3 | Cheap model (blocked) | `model: gpt-5-nano` once copilot-cli #3891 ships | Declared model finally honoured under BYOK → ~1 AIC. Blocked until the CLI fix lands. |
| 4 | Off-Copilot compare | `engine: claude` + `model: claude-haiku-4-5` (needs an Anthropic key) | Honours the declared model, leaves the Copilot proxy path entirely, ≤5 AIC. |
| 5 | Output target | step-summary-only vs PR comment | Confirm the markdown renders identically; pick the cheapest safe-output shape. |

Add rows as questions arise. When an experiment runs, move its finding into the
per-workflow cost log (e.g. `pr-checks-summary-cost.md`) and mark it done here.
