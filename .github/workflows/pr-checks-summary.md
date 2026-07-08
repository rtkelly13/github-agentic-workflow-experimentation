---
# Experiment 1 — PR-checks advisory summary (cost-probe baseline).
#
# A minimal agentic workflow that turns prepared CI signals — code coverage,
# quality-gate outcomes, and the slowest unit tests — into a single markdown
# summary with a short list of recommended actions. Modelled on a typical repo's
# PR-checks advisory comment.
#
# The signals below are inlined so the run is deterministic and cheap: the agent
# only reasons over text and emits one markdown message, so the only variable
# under study is engine/harness cost and behaviour.
#
# No `max-turns`: capping turns makes the copilot CLI 429 with "Maximum LLM
# invocations exceeded (N/N)" when its agentic loop wants a final invocation to
# terminate — so the agent job goes red even though the work finished. Letting
# the loop end naturally keeps the job green; cost is bounded by the firewall's
# AI-Credit ceiling, not the turn count.
on:
  pull_request:
    types: [opened, synchronize, reopened]
  workflow_dispatch: {}

permissions:
  contents: read
  pull-requests: read
  # Copilot inference via the built-in GITHUB_TOKEN (no PAT secret). In a personal
  # repo this bills personal Copilot quota.
  copilot-requests: write

engine:
  id: copilot

safe-outputs:
  add-comment:
    hide-older-comments: true
---

# PR checks advisory summary

You are an advisory PR-checks summariser. Using **only** the prepared signals
inlined below, produce a single markdown summary. Do not run any tools, do not
fetch anything, and do not re-compute — these values are already prepared.
Produce the summary in one pass.

## Code coverage (prepared)

```
Coverage changed versus `main`: 81.20% → 79.85% (-1.35pp) across 312 files.
Two files regressed: src/pipeline/loader.py (-8.4pp), src/pipeline/transform.py (-3.1pp).

| Metric          | Value                    |
|-----------------|--------------------------|
| Current         | 79.85% (24,910/31,196)   |
| Baseline (main) | 81.20% (25,331/31,196)   |
| Delta           | -1.35pp                  |
| Files compared  | 312                      |
```

## Quality gate outcomes (prepared)

```
Ruff (lint):          passed
BasedPyright (types): failed — 3 errors in src/pipeline/loader.py
Unit tests:           passed (1,204 passed, 0 failed, 7 skipped)
Coverage threshold:   failed — 79.85% is below the 80.00% gate
```

## Longest-running unit tests (prepared, top 5)

```
| # | Test                                                        | Duration (s) |
|---|-------------------------------------------------------------|--------------|
| 1 | tests/integration/test_loader.py::test_full_ingest          | 12.84        |
| 2 | tests/integration/test_transform.py::test_wide_join         | 9.51         |
| 3 | tests/integration/test_export.py::test_parquet_roundtrip    | 7.02         |
| 4 | tests/unit/test_schema.py::test_large_schema_validation     | 4.88         |
| 5 | tests/unit/test_cli.py::test_help_renders                   | 3.10         |
```

## Output

Write a markdown summary with exactly these four sections:

1. **Code coverage** — restate the headline line, then the metric table. Call
   out the regression explicitly (delta is negative) and name the two regressed
   files.
2. **Quality checks** — a small table of Ruff / BasedPyright / Unit tests /
   Coverage threshold with a ✅ or ❌ per the outcomes above.
3. **Longest-running tests** — reproduce the top-5 table under a collapsible
   `<details>` block titled "⏱ Longest-running tests".
4. **Recommended actions** — a short bullet list of the concrete actions to take
   to get this PR green, derived only from the failures above (fix the 3 type
   errors in `loader.py`, restore coverage above the 80% gate by covering the two
   regressed files). If everything had passed, state that no action is required.

End with one line noting this is an advisory summary and does not itself gate merge.
Keep it tight. Emit only the markdown summary.
