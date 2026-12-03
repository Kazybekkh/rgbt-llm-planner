# Implementation plan

Work through these stages in order. Keep each stage small enough to test before starting the next. Do not implement the real-robot path until the mock loop, safety layer, and tests are in place.

## (a) Skill registry and JSON schema validation

- Define the built-in skills from `prompts/planner_system_prompt.md`: `run_policy`, `look`, `wait`, `ask_human`, and `stop`, including their argument schemas.
- Parse and validate planner output as JSON of the form `{"reasoning": "...", "skill": "...", "args": {...}}`.
- Reject unknown skills, missing or extra args, non-JSON, and any payload that looks like joint or motor commands.
- Add unit tests for valid and invalid planner output.

## (b) LLM client abstraction

- Add a provider-agnostic client interface (send the system prompt plus a step payload, receive text).
- Implement OpenAI and Gemini adapters, selected by environment variables. Leave room for more providers.
- Read `OPENAI_API_KEY`, `GEMINI_API_KEY`, and `PLANNER_MODEL` from the environment. Never hardcode keys or a single provider.
- Stub the client in tests so unit tests do not need live API calls.

## (c) Mock robot and policy

- Build a mock robot with two SO-101 arms, a head OAK-T (RGB + thermal), and left/right wrist cameras.
- Simulate reliability weights, skill success/failure/timeout, and basic scene descriptions.
- Mock `run_policy` as a delayed skill result, not as a real VLA forward pass.
- Remember that the real OAK-T thermal stream is slower than RGB, and that frames must be timestamp-synced. The mock should expose the same observation interface.

## (d) Planner loop

- Implement the step loop: collect context, call the LLM, validate, run the skill through the safety layer, record the result, repeat.
- Enforce the prompt rules in code as well as in the prompt:
  - one skill per step
  - if a modality weight is below 0.3, do not use it alone for target choice (the planner should re-look, wait, or rely on the other modality)
  - if both modalities are below 0.3, or the same skill fails twice, call `ask_human`
  - if the scene looks unsafe, call `stop`
- Cover retry, `ask_human`, and `stop` with tests on the mock.

## (e) Reliability-weight input interface

- Define a typed interface for fusion-gate weights, for example `{"rgb": float, "thermal": float}`, with validation (values in `[0, 1]`, required keys).
- Pass the latest weights into every planner step.
- Later, wire this to the real SmolVLA gate. For now, the mock can inject or script the weights so tests can trigger the low-reliability rules.

## (f) JSONL logging

- Append one record per step with planner reasoning, skill and args, gate reliability weights, and skill results (see `AGENTS.md`).
- Add a small helper or script to read the JSONL and summarise or plot reasoning against the weights over a run.
- Add tests that a mock episode writes well-formed logs.

## (g) Real LeRobot and SmolVLA integration (behind a flag)

- Only after (a) to (f) are working and tested.
- Behind `REAL_ROBOT=1` (or an equivalent explicit flag, default off):
  - talk to the dual SO-101 arms through LeRobot
  - capture the Luxonis OAK-T through the DepthAI SDK, timestamp-syncing RGB and thermal
  - capture both wrist cameras
  - send `run_policy` sub-tasks to the fine-tuned SmolVLA policy
  - feed live gate reliability weights into the planner
- Still run every command through the safety layer (joint limits, e-stop).
- Do not enable the flag in tests. Add a pre-flight safety review (see the `safety-review` skill) before any real-hardware run.
