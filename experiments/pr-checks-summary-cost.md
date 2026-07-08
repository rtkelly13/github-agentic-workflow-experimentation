# Experiment log — pr-checks-summary

Goal: produce a clean PR-checks advisory markdown summary (code coverage, quality
checks, longest-running tests, recommended actions) as cheaply as possible on the
copilot engine, with a **green** agent job.

Each experiment is one commit. The commit message records the run id and the
measured AI-Credit (AIC) cost, read from the run's usage artifact
(`usage/agent/token_usage.jsonl` per-turn + `agent_usage.json` total) or the run's
job-summary page.

## Design decisions carried in from prior probing

- **Model:** no `model:` override. Under the copilot BYOK proxy the declared model
  is ignored (`availableModels=[]`); copilot's default is honoured and is what
  bills. Named cheap models are silently upgraded; aliases hard-error.
- **Turns:** no `max-turns`. A finite cap makes the copilot CLI 429 with
  "Maximum LLM invocations exceeded (N/N)" when its loop wants a terminal
  invocation — the work finishes but the job goes red. Raising the cap only moves
  the error to (N+1/N+1) and bills another turn. Extra turns are cheap anyway:
  the large uncached ambient-context floor is billed once, later turns hit cache.
- **Billing:** built-in `GITHUB_TOKEN` + `copilot-requests: write` (no PAT). In a
  personal repo this draws on personal Copilot quota.

## Results

| Exp | Run | Config | AIC | Billed model | Turns | Finding |
|-----|-----|--------|-----|--------------|-------|---------|
| 1   | _pending_ | copilot, no model, no max-turns | _tbd_ | _tbd_ | _tbd_ | Baseline: does it go green and what does one summary cost? |
