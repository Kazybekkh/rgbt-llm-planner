---
name: safety-review
description: Checklist to complete before enabling the real robot flag. Use before any LeRobot or live-arm run, or when reviewing whether the safety layer is complete enough for hardware.
---

# Safety review before real hardware

Do not set `REAL_ROBOT=1` until every item below is satisfied. The mock loop can run without this review.

## Code and tests

- [ ] The planner cannot emit joint angles or motor commands. Invalid output is rejected by schema validation.
- [ ] Every skill call goes through the safety layer. There is no direct planner-to-hardware path.
- [ ] Joint limits for both SO-101 arms are enforced in code.
- [ ] A software e-stop exists and is tested. It stops both arms.
- [ ] `ask_human` and `stop` actually halt further policy execution.
- [ ] Pytest passes without `REAL_ROBOT=1`. No test moves the real robot.
- [ ] Secrets stay in the environment, not in the repo.

## Sensors and policy

- [ ] Luxonis OAK-T is opened through the DepthAI SDK.
- [ ] RGB (Sony IMX462, 650 nm IR-cut) and the built-in thermal stream are timestamp-synced, accounting for the lower thermal frame rate.
- [ ] Both wrist cameras are present in the observation interface.
- [ ] Live fusion-gate reliability weights are passed into each planner step.
- [ ] `run_policy` calls the intended SmolVLA checkpoint, not a random or untested policy.

## Physical setup

- [ ] Workspace is clear. No person is inside the arm reach unless that is an explicit, supervised test of `stop`.
- [ ] Hardware e-stop is in reach of the operator.
- [ ] A first run uses a slow, short, reversible task, with the operator watching the full time.

If any box is unchecked, keep `REAL_ROBOT` off and go back to the mock.
