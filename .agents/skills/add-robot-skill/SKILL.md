---
name: add-robot-skill
description: Add a new high-level skill to the planner skill registry, including schema, safety checks, prompt updates, and tests. Use when introducing a skill the LLM may call, or when changing skill names or arguments.
---

# Add a robot skill

The planner may only call skills listed in the registry and in `prompts/planner_system_prompt.md`. Those two lists must stay in sync.

## Steps

1. Choose a snake_case name and a tight argument schema. Skills are high-level (`run_policy`, `look`, `wait`). They must not accept joint angles, motor commands, or raw actuator targets.
2. Register the skill with its name, argument types, allowed values (for example `arm` is `left` or `right`, `view` is `head`, `left_wrist`, or `right_wrist`), and a short description.
3. Route the skill through the safety layer. Add any extra checks this skill needs (workspace, temperature, collision, e-stop). There is no direct path to LeRobot or to the policy.
4. Update the "Available skills" list and any rules in `prompts/planner_system_prompt.md` so the LLM sees the same names and arguments.
5. If the skill is only safe on the mock, refuse it when `REAL_ROBOT=1` until the hardware path is ready.
6. Add unit tests: valid args, invalid args, schema rejection, and at least one safety-layer rejection case.
7. Run `ruff check .` and `pytest`.

## Do not

- Do not let a skill take or return joint commands.
- Do not update the prompt without updating the registry, or the other way around.
