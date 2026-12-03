# rgbt-llm-planner

LLM planner layer for Kazybek Khairulla's ECM3401 FYP extension, "Reliability-Aware RGB-Thermal Fusion for Robotic Manipulation".

The planner chooses high-level skills only. A fine-tuned SmolVLA policy with RGB-thermal reliability-gated fusion executes those skills on a dual SO-101 arm setup (LeRobot), with a head Luxonis OAK-T (RGB + thermal) and a wrist camera on each arm. Compute is an NVIDIA Jetson AGX Thor. Joint limits and the e-stop stay in plain code. The default path is a mock robot; the real hardware is reached only behind an explicit flag.

This repository is a starting skeleton for OpenAI Codex. See `AGENTS.md` for agent instructions and `PLAN.md` for the staged build list. The planner system prompt is in `prompts/planner_system_prompt.md`.

## Setup

```bash
python -m pip install -e ".[dev]"
cp .env.example .env
# fill in keys locally, never commit .env
pytest
```

Configure the LLM with `OPENAI_API_KEY`, `GEMINI_API_KEY`, and `PLANNER_MODEL`. Providers are pluggable. Do not hardcode keys.
