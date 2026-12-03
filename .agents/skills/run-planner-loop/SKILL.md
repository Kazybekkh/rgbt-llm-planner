---
name: run-planner-loop
description: Run the LLM planner against the mock robot (default). Use when testing the planner loop, reliability-weight rules, or skill retry and ask_human behaviour without touching real hardware.
---

# Run the planner loop (mock)

Default to the mock. Do not set `REAL_ROBOT=1` for this skill.

## Setup

1. `python -m pip install -e ".[dev]"`
2. Copy `.env.example` to `.env` if you need a live LLM. For tests, stub the client instead.
3. Confirm `REAL_ROBOT` is unset or `0`.

## Run

Once the loop exists (see `PLAN.md` stage (d)), run it from the repo root against the mock, with a short task instruction such as "pick the hot cup". Pass scripted or injected reliability weights so you can exercise:

- normal weights (both modalities usable)
- one modality below 0.3 (planner should re-look, wait, or rely on the other)
- both modalities below 0.3 (must reach `ask_human`)
- the same skill failing twice (must reach `ask_human`)
- an unsafe scene (must reach `stop`)

## Check

- The planner output is valid JSON and names exactly one registered skill.
- Every skill went through the safety layer.
- A JSONL log was written with reasoning and gate weights side by side.
- No joint or motor commands appear in logs or in model output.

If the loop is not implemented yet, implement stages (a) to (d) in `PLAN.md` first, then rerun.
