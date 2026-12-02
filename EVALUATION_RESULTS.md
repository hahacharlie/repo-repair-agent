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
The evaluation contains two repository samples, nine known sequential issues,
and six total runs: one run for each repository and pipeline combination.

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

| Repository | Pipeline | Tasks repaired | Correct repair rate | Total tokens | Total runtime | Repair rounds | Result |
|---|---|---:|---:|---:|---:|---:|---|
| `uv` | Proposed | 6/6 | 100.00% (1/1) | 292,356 | 1689.27s | 6 | Passed: build and 5,607 tests passed |
| `uv` | Stakeholder baseline | 0/6 | N/A (0/0) | 0 | 71.47s | 0 | Execution only: tests were not detected |
| `uv` | Fixer-only baseline | 0/6 | N/A (0/0) | 0 | 70.93s | 0 | Execution only: tests were not detected |
| `scrcpy` | Proposed | 3/3 | 100.00% (1/1) | 574,690 | 1545.76s | 7 | Passed: build and 12 tests passed |
| `scrcpy` | Stakeholder baseline | 0/3 | 0.00% (0/1) | 18,536 | 40.66s | 3 | Failed: unsupported package-install response |
| `scrcpy` | Fixer-only baseline | 0/3 | 0.00% (0/1) | 105,408 | 489.00s | 4 | Execution only: build passed, but tests were not detected |

The task counts describe the known sequential blockers in each repository.
Correct Repair Rate is calculated at the repository-run level by the repair
agent. A run is correct only when an original failure is observed, the final
application or build passes, and the detected tests pass. A run in which the
pipeline does not detect the test command is not treated as a verified repair.
Repair rounds are the action or failed-response records stored in
`report.json` history.

## Results analysis

The proposed system was the only pipeline that produced verified results for
both repositories. For `uv`, it installed the missing tools required by the
documented test workflow; the final build passed and all 5,607 tests passed.
For `scrcpy`, it prepared the native libraries, Java, and Android SDK; the
final build passed and all 12 Meson tests passed.

The Stakeholder and Fixer-only baselines ran `cargo build` successfully for
`uv` but did not detect or run the repository's `cargo nextest` command. Their
reports therefore show `execution_only` and Correct Repair Rate `N/A`, rather
than a successful repair.

On `scrcpy`, the Stakeholder baseline stopped after three responses that could
not be converted into a supported package-install action. The Fixer-only
baseline downloaded a prebuilt server and made the build pass, but it did not
detect or run the tests, so its Correct Repair Rate was 0%. In the proposed
run, the Judge rejected the same prebuilt-server approach because it bypassed
the Android server build. The Fixer then configured the Android SDK and
completed the intended build and tests.

The proposed pipeline used more tokens and runtime than both baselines. That
additional cost came from command planning, repository exploration, Judge
review, environment preparation, and repeated verification. The baseline
runs used fewer resources because they either stopped early or did not perform
the required tests, so their lower cost does not represent an equivalent
verified repair.

These measurements are one run for each pipeline and repository combination.
They support the comparison for these two multi-issue repositories but do not
claim that the same performance will hold for every repository.

## Success criteria

The final success criteria require the original failure to be resolved, the
application or build to pass, all detected tests to pass, and the tests to
remain unchanged. The proposed system met all four criteria on both `uv` and
`scrcpy`: their original failures were removed, both builds passed, all 5,607
`uv` tests and all 12 `scrcpy` tests passed, and no test files were changed.

Neither baseline produced a verified repair. Both baselines built `uv` but did
not detect or run its tests. On `scrcpy`, the Stakeholder baseline failed before
the build completed, while the Fixer-only baseline built the repository but did
not detect or run its tests. Therefore, those runs did not satisfy the complete
success criteria even when a build passed.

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

The committed `report.json` files provide the structured execution evidence.
Agent Logs remain local because they can contain repository source code and
are excluded by `.gitignore`.
