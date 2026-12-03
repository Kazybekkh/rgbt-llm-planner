---
name: log-and-analyse
description: Write and analyse JSONL logs of planner reasoning alongside fusion-gate reliability weights. Use when adding logging, debugging a run, or preparing figures of how the planner reacts as RGB or thermal confidence changes.
---

# Log and analyse planner runs

## What to log

Each step appends one JSONL line including timestamp, task, skill and args, planner reasoning, fusion gate reliability weights, last and current skill results, and the model or provider name (never keys). See `AGENTS.md`.

Store runs under `logs/` (gitignored). Use a new file per episode, with a stable field schema.

## Analyse

Once a helper exists (stage (f) in `PLAN.md`):

1. Load one or more JSONL run files.
2. Summarise skill counts, `ask_human` and `stop` events, and steps where a modality weight was below 0.3.
3. Plot reliability weights over time, and annotate each step with the chosen skill and a short reasoning label.
4. Flag violations: a `run_policy` target choice when the only supporting modality was below 0.3, a third retry of the same failing skill, or a missing safety-layer pass.

If the helper is missing, add a small script or module under `planner/` plus tests that a mock episode produces parseable JSONL. Do not commit real run logs that might contain scene images of people or any secrets.
