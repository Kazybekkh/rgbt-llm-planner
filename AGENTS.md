# AGENTS.md

Instructions for coding agents (including OpenAI Codex) working in this repository.

## Project goal

This is an extension of Kazybek Khairulla's ECM3401 FYP, "Reliability-Aware RGB-Thermal Fusion for Robotic Manipulation".

Build an LLM planner layer for a dual-arm robot. The LLM picks high-level skills and never outputs motor commands. A fine-tuned SmolVLA policy with RGB-thermal reliability-gated fusion executes each skill. Safety (joint limits, e-stop) stays in plain code, not in the prompt.

The research angle is to give the planner the fusion gate's reliability weights, so it can slow down, re-look, switch modality, or ask for help when RGB or thermal degrades.

## Architecture

Keep this stack, in this order:

1. LLM planner. A pluggable client (OpenAI, Gemini, and later others) configured only by environment variables. It receives the task, a short scene description, camera frames or their references, the fusion gate reliability weights, and the last skill result. It returns one JSON skill call.
2. Skill API. Validate every planner response against a JSON schema. Reject anything that is not exactly one known skill with valid arguments.
3. Safety layer. Every skill call, including those meant for the mock, must go through this layer. It enforces joint limits, collision and workspace checks, and a software e-stop. The LLM must never be able to bypass it.
4. SmolVLA policy. Runs `run_policy` sub-tasks with RGB-thermal reliability-gated fusion.
5. LeRobot hardware, or a mock of it. Dual SO-101 arms, head OAK-T, and wrist cameras. The real robot is only reached when an explicit flag is set (for example `REAL_ROBOT=1`). Default to simulation or mock.

Do not add a path from the planner to joint angles or motor commands.

## Hardware

- Arms: two SO-101 arms, controlled through LeRobot.
- Head camera: Luxonis OAK-T (OAK Thermal).
  - RGB sensor: Sony IMX462 with a 650 nm IR-cut filter.
  - Thermal sensor: the OAK-T's built-in thermal module.
  - Access the camera through the DepthAI SDK.
  - The thermal stream runs at a lower frame rate than RGB, so RGB and thermal frames must be timestamp-synced before they are shown to the planner or the policy.
- Wrist cameras: one on each arm.
- Compute: NVIDIA Jetson AGX Thor.

When you write camera or observation code, treat timestamp sync as a requirement, not an optional nicety.

## Repository layout

- `prompts/planner_system_prompt.md`: the planner system prompt. Keep skill names and the JSON response schema in sync with the skill registry.
- `PLAN.md`: staged implementation plan. Work through it in order unless a later stage is blocked.
- `.agents/skills/`: Codex skills for common workflows (adding a robot skill, running the mock loop, logging and analysis, safety review).
- `planner/`: Python package. Start here. Keep the LLM client, skill registry, safety layer, planner loop, logging, and hardware or mock adapters as separate modules once you implement them.
- `tests/`: pytest tests. Mock first. No test should move the real robot.
- `.env.example`: the environment variables the planner needs. Copy to `.env` locally. Never commit `.env` or API keys.

## Coding conventions

- Python 3.10 or newer.
- Type hints on public functions and data structures.
- Lint and format with Ruff.
- Tests with pytest.
- No secrets, API keys, or tokens in source, commit history, logs, or fixtures. Read them from the environment.
- LLM backends are pluggable and selected by env vars such as `PLANNER_MODEL`, `OPENAI_API_KEY`, and `GEMINI_API_KEY`. Do not hardcode a provider or a model name as the only option.
- Prefer small, testable modules over a single script.
- Do not use em dashes in comments, docs, or user-facing strings.

## How to run tests

From the repo root, with the package installable in editable mode:

```bash
python -m pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest
```

All tests must run without real network access to a robot and without `REAL_ROBOT=1`. If a test needs an LLM, stub the client.

## Logging for analysis

Each planner step must append one JSONL record (for example under `logs/`) that includes at least:

- timestamp
- task instruction
- skill name and args
- planner `reasoning`
- fusion gate reliability weights (for example `{"rgb": 0.82, "thermal": 0.18}`)
- last skill result, and this step's result
- model and provider used (names only, never keys)

This log is for report figures and later analysis. Keep the format stable.

## Hard rules

1. The LLM never emits joint commands, motor commands, or raw actuator targets. If a model response includes them, reject it.
2. Every skill call goes through the safety layer. No direct calls from the planner to LeRobot or to the policy.
3. No secrets in code.
4. Simulation or mock first. The real robot is behind a flag, default off. Refuse to enable it if the safety layer is incomplete.
5. If both reliability weights are below 0.3, or the same skill fails twice, the loop must follow the prompt and end up at `ask_human` (or `stop` if unsafe).
6. Joint limits and the e-stop live in code, not in the prompt.
