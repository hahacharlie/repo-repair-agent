# Final Evaluation Results

This evaluation compares the proposed pipeline with the stakeholder and
Fixer-only baselines on the same two repositories. All runs use Docker and the
same repository copies.

## Dataset sources

| Dataset | Public source | Evaluated copy |
|---|---|---|
| `uv` | [astral-sh/uv](https://github.com/astral-sh/uv) | `input/broken_repos/uv/` in the final project commit |
| `scrcpy` | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | `input/broken_repos/scrcpy/` in the final project commit |

The committed copies are used by every pipeline so that all systems receive
the same files and failures. These repositories were selected because they
contain multiple failures relevant to the stakeholder's need to repair source,
dependency, build, and execution problems.

## Evaluation tasks

| Repository | Build system | Evaluated issues | Task count |
|---|---|---|---:|
| `uv` | Rust and Cargo | Missing `cargo-nextest`; missing Python 3.12; incompatible temporary filesystem; missing `git-lfs`; missing SSH client; missing Node.js | 6 |
| `scrcpy` | C, Meson, and Gradle | Missing native development libraries; `gradlew` lacks execute permission; missing server artifact or build configuration | 3 |
| **Total** |  |  | **9** |

One issue is counted as one evaluation task. A task is successful only when its
failure is resolved and the available application, build, and test checks pass.

## Run the evaluation

Start Docker, open a terminal in the project root, and add the ASU Voyager API
key to `.env` as explained in the README. Then paste this command into a Bash
terminal. The `&&` operators run the six evaluations in sequence and stop if a
command exits with an error.

```bash
uv run repo-repair-agent input/broken_repos/uv --backend docker --allow-docker-pull --agent-logs --output results/final_evaluation/proposed && \
uv run repo-repair-agent input/broken_repos/scrcpy --backend docker --allow-docker-pull --agent-logs --output results/final_evaluation/proposed && \
uv run repo-repair-agent input/broken_repos/uv --baseline stakeholder --backend docker --allow-docker-pull --agent-logs --output results/final_evaluation/stakeholder && \
uv run repo-repair-agent input/broken_repos/scrcpy --baseline stakeholder --backend docker --allow-docker-pull --agent-logs --output results/final_evaluation/stakeholder && \
uv run repo-repair-agent input/broken_repos/uv --baseline fixer-only --backend docker --allow-docker-pull --agent-logs --output results/final_evaluation/fixer-only && \
uv run repo-repair-agent input/broken_repos/scrcpy --baseline fixer-only --backend docker --allow-docker-pull --agent-logs --output results/final_evaluation/fixer-only
```

The proposed system, stakeholder baseline, and Fixer-only baseline must all use
the same committed repository copies and the conditions listed below. Record a
task as repaired only when its original failure is removed and the final build
and detected tests pass. Copy the measured task result, Correct Repair Rate,
Total Tokens, Total Run Time, and repair rounds from each `report.json` into the
results table.

## Results

Replace `Pending` with values from each generated `report.json` after all six
runs finish.

| Repository | Pipeline | Tasks repaired | Correct repair rate | Total tokens | Total runtime | Repair rounds | Result |
|---|---|---:|---:|---:|---:|---:|---|
| `uv` | Proposed | Pending | Pending | Pending | Pending | Pending | Pending |
| `uv` | Stakeholder baseline | Pending | Pending | Pending | Pending | Pending | Pending |
| `uv` | Fixer-only baseline | Pending | Pending | Pending | Pending | Pending | Pending |
| `scrcpy` | Proposed | Pending | Pending | Pending | Pending | Pending | Pending |
| `scrcpy` | Stakeholder baseline | Pending | Pending | Pending | Pending | Pending | Pending |
| `scrcpy` | Fixer-only baseline | Pending | Pending | Pending | Pending | Pending | Pending |

## Evaluation conditions

- Execution backend: Docker
- Repair-round limit: 30
- Command timeout: 7,200 seconds per command
- Combined Fixer and Judge API time limit: 7,200 seconds per run
- Agent Logs: enabled
- Proposed and Fixer-only Fixer model: `kimi-k2-7-code`
- Proposed Judge model: `qwen3-235b-a22b`
- Stakeholder baseline Fixer model: `qwen3-coder-30b-a3b-instruct`
- Stakeholder baseline Judge model: `qwen3-235b-a22b-instruct-2507`

## Result files

- Proposed: `results/final_evaluation/proposed/<repository>/report.json`
- Stakeholder: `results/final_evaluation/stakeholder/<repository>/report.json`
- Fixer-only: `results/final_evaluation/fixer-only/<repository>/report.json`
