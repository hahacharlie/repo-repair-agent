# Baseline and repo-repair-agent: comparison on 10 repositories

This document compares two systems on 10 repositories:

- **Baseline:** the stakeholder Fixer-Judge system from
  [sakethreddy26/capstone-proposal](https://github.com/sakethreddy26/capstone-proposal),
  commit `2b0cade`. This repository runs it with `--baseline stakeholder`.
- **repo-repair-agent:** the proposed mode of this repository (the default
  mode).

**Read this first:** the two sets of runs are measured, but the conditions
are not the same.

| Condition | Baseline | repo-repair-agent |
| --- | --- | --- |
| Run date | 2026-12-01 | 2026-11-22 |
| Reports | `results/stakeholder/<name>/report.json` (not in git) | `results/<name>/report.json` |
| Fixtures | As they are on `main` now | As they were on 2026-11-22. Some fixtures changed after that date. |
| Build and test commands | The default commands of the build system | Commands that the Judge selected |
| Limits | 30 rounds, 7200 seconds for each command | The same |

Thus the first failure is not the same in each row. Section 2 shows the
first failure of each run.

## 1. What each system can do

An **action** is one step that the Fixer can request.

| Topic | Baseline | repo-repair-agent |
| --- | --- | --- |
| Fixer model | `qwen3-coder-30b-a3b-instruct` | `kimi-k2-7-code` |
| Judge model | `qwen3-235b-a22b-instruct-2507` | `qwen3-235b-a22b`. The model gateway gives the same model for this name (checked on 2026-12-01). |
| Repair actions | `install`: one language package (`pip install`, `cargo add`, `go get`). `edit`: one full file. `give_up`. | `install`, `edit`, `give_up`, and two more: `run` (a shell command in the sandbox, as the build user or as root) and `commands` (replace the build and test commands). |
| Look actions | None. The harness selects the files that the Fixer sees. | `read`, `search`, `inspect`. |
| Build and test commands | The default commands of the build system, for example `cargo build` and `cargo test`. | The Judge selects them from the README, the root files, and the CI files. The Fixer can replace them. |
| Judge review | `edit` only. The Judge sees the file before and after the edit. It does not see the error. | `run`, `edit`, and `commands`. The Judge sees the failure and the history. |
| An edit that does not help | Stays in the work copy. | The harness undoes it. |
| The same action against the same failure | Permitted. | The harness rejects it. |

## 2. The 10 repositories

**Selection rule:** the 10 repositories that ran in the Docker sandbox, failed
on the first run of repo-repair-agent, and passed their tests after its
repair.

### 2.1 Results

| # | Repository | Build system | Baseline: first failure | Baseline: what the Fixer did | Baseline result | repo-repair-agent: first failure | repo-repair-agent: what it did | repo-repair-agent result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | alacritty | Cargo | Build: the `fontconfig` library is absent. | Asked three times for `apt-get install libfontconfig1-dev pkg-config`. The harness refused each request. | Not repaired | Build: the `fontconfig` library is absent. | One root `apt-get install` of the necessary libraries. | Repaired, tests pass |
| 2 | bat | Cargo | None. `cargo build` and `cargo test` pass. | Nothing. | No repair needed | Build: `build/main.rs` is absent. | Restored `build/` from the published 0.26.1 package. Edited `build/syntax_mapping.rs`. Made two test helper scripts executable. | Repaired, tests pass |
| 3 | frp | Go | Build: `go build ./...` cannot find the `dist` folders of the web pages. | Gave up in round 1. It said that the web pages must be built first. | Not repaired | Tests: `hack/run-e2e.sh` is not executable. | `chmod +x hack/run-e2e.sh`. | Repaired, tests pass |
| 4 | fzf | Go | None. `go build ./...` and `go test ./...` pass. | Nothing. | No repair needed | Build: the Makefile cannot find the version, because the copy is not a git repository. | Added `FZF_VERSION` and `FZF_REVISION` to the environment file of the sandbox. | Repaired, tests pass |
| 5 | hugo | Go | None. `go build ./...` and `go test ./...` pass. | Nothing. | No repair needed | Tests: `check.sh` cannot find the `bc` tool. | Root `apt-get install bc`. | Repaired, tests pass |
| 6 | kubernetes | Go | Tests: `go test ./...` fails. | Asked for `./hack/install-etcd.sh`, then two times for `apt-get install etcd`. The harness refused each request. | Not repaired | Build: the Makefile is absent. | Restored `build/root/Makefile` and two `build` folders in `vendor/` from upstream. Installed `jq`. Set the Go folders in the environment file. | Repaired, tests pass on the second run |
| 7 | rustdesk | Cargo | Build: the X11 library (`x11.pc`) is absent. | Asked three times for `apt-get install libx11-dev pkg-config`. The harness refused each request. | Not repaired | Build: `libs/hbb_common` is absent. | Cloned `hbb_common`. Installed system libraries in three root steps. Set `CXXFLAGS`. Added the feature `linux-pkg-config` to the commands. Wrote a pkg-config file for `libyuv`. | Repaired, tests pass |
| 8 | scrcpy | Meson | Build: `libavformat` is absent. | Asked three times for a system install of the FFmpeg and SDL3 libraries (`apt-get install` or `apt install`). The harness refused each request. | Not repaired | Build: `libavformat` is absent. | Root install of the FFmpeg, SDL3, and USB libraries. `chmod +x gradlew`. Changed the build command: it downloads the released server file, checks its SHA-256, and builds the client. | Repaired, tests pass |
| 9 | uv | Cargo | None. `cargo build` passes. The harness found no tests. | Nothing. | No repair needed, build only | Tests: `cargo nextest` is not installed. | Installed `cargo-nextest`. Installed Python versions. Set `TMPDIR` to `/ramdisk`. Installed `git-lfs`, `openssh-client`, and `nodejs`. | Repaired, tests pass |
| 10 | vaultwarden | Cargo | Build: OpenSSL is absent. | Asked three times for `apt-get install libssl-dev pkg-config`. The harness refused each request. | Not repaired | Build: OpenSSL is absent. | Installed the OpenSSL, MySQL, and PostgreSQL libraries. Added the three database features to the commands. Edited `Cargo.toml`. Set `MYSQLCLIENT_VERSION`. Set `mysqlclient-sys` to 0.5.3. | Repaired, tests pass |

Why the harness refused the requests: the baseline accepts only a command
that installs one language package (`pip install`, `cargo add`, `go get`).
After three Fixer replies in sequence that the harness cannot use, the run
stops.

### 2.2 Cost and actions

Column definitions:

- **Approved repair actions:** the `run`, `commands`, and `edit` actions that
  the Judge approved in the repo-repair-agent run.
- **Baseline has:** how many of these actions the baseline can also request.
- **Rounds:** all Fixer actions that used a round. This includes rejected,
  refused, and invalid actions.

| # | Repository | Approved repair actions (`run` / `commands` / `edit`) | Baseline has | Rounds: baseline | Rounds: repo-repair-agent | Minutes: baseline | Minutes: repo-repair-agent | Tokens: baseline | Tokens: repo-repair-agent |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | alacritty | 1 / 0 / 0 | 0 of 1 | 3 | 1 | <1 | 2 | 11k | 35k |
| 2 | bat | 3 / 0 / 1 | 1 of 4 | 0 | 8 | 13 | 22 | 0 | 688k |
| 3 | frp | 1 / 0 / 0 | 0 of 1 | 1 | 1 | <1 | 3 | 5k | 70k |
| 4 | fzf | 1 / 0 / 0 | 0 of 1 | 0 | 1 | <1 | 2 | 0 | 88k |
| 5 | hugo | 1 / 0 / 0 | 0 of 1 | 0 | 1 | 12 | 5 | 0 | 48k |
| 6 | kubernetes | 5 / 0 / 0 | 0 of 5 | 3 | 6 | 29 | 55 | 53k | 855k |
| 7 | rustdesk | 7 / 1 / 0 | 0 of 8 | 3 | 9 | 2 | 29 | 38k | 733k |
| 8 | scrcpy | 2 / 1 / 0 | 0 of 3 | 3 | 3 | 2 | 7 | 16k | 123k |
| 9 | uv | 7 / 0 / 0 | 0 of 7 | 0 | 10 | 1 | 77 | 0 | 1835k |
| 10 | vaultwarden | 4 / 1 / 1 | 1 of 6 | 3 | 7 | 2 | 25 | 35k | 588k |
| | **Total** | **32 / 3 / 2 = 37** | **2 of 37** | **16** | **47** | **62** | **226** | **157k** | **5063k** |

The totals come from the values before rounding.

### 2.3 Summary

| Item | Baseline | repo-repair-agent |
| --- | --- | --- |
| First run failed | 6 of 10 | 10 of 10 |
| Repaired | 0 | 10 |
| Correct repair rate (the metric in `src/metrics.py`) | 0 of 6 (0%) | 10 of 10 (100%) |
| No repair needed | 4 (bat, fzf, hugo, and uv with build only) | 0 |
| Model requests | 16 | 232 |
| Judge requests | 0 | 48 |

## 3. What the results show

- **The baseline repaired none of the 6 repositories that failed.**
  repo-repair-agent repaired all 10.
- **The baseline Fixer found the cause, but it could not do the repair.** In
  5 of the 6 failed runs, the Fixer asked for a system command. For alacritty,
  scrcpy, and vaultwarden, it asked for an `apt-get install` of the same kind
  of libraries that repo-repair-agent installed. The baseline has no action
  for a system command. repo-repair-agent has the `run` action.
- **The baseline has 2 of the 37 approved repair actions.** Both are `edit`
  actions. The other 35 are `run` and `commands` actions.
- **4 repositories showed no failure to the baseline.** For fzf and hugo, the
  default commands do not use the Makefile or `check.sh`, so the failure that
  repo-repair-agent repaired did not occur. For uv, the harness found no
  tests, so only the build ran. For bat, the build and the tests pass on the
  fixture as it is now.
- **The baseline Judge did no work.** The Fixer proposed no edit in the 10
  runs, and the baseline Judge reviews edits only.
- **The baseline is cheap because it stops early.** It used 16 model requests
  and approximately 0.16 million tokens. repo-repair-agent used 232 requests
  and approximately 5.06 million tokens.

## 4. Limits

- **The fixtures are not the same.** The repo-repair-agent reports are from
  2026-11-22. The baseline ran on the fixtures of 2026-12-01. bat and rustdesk
  show a change: the files that were absent on 2026-11-22 (`build/main.rs`,
  `libs/hbb_common`) did not cause a failure in the baseline run.
  repo-repair-agent was not run again on the fixtures of 2026-12-01.
- **The commands are not the same.** The baseline uses the default commands,
  and it found no tests for alacritty, rustdesk, scrcpy, uv, and vaultwarden.
  Thus "no repair needed" for the baseline proves less than a pass of
  repo-repair-agent, which ran the test commands that the Judge selected.
- **The first failure is the same in three rows only:** alacritty, scrcpy,
  and vaultwarden. These rows are the most direct comparison.
- **The baseline is the copy in this repository** (`src/baselines.py`). It was
  not compared again with the original code for this document.
- **The stop rule ended 5 baseline runs at round 3.** The harness stops a run
  after three Fixer replies in sequence that it cannot use. The limit of 30
  rounds was not reached.
- **Each baseline run is one run.** A second run can give a different Fixer
  reply.
- **Minutes include the load of other runs.** Two baseline runs were active at
  the same time. The repo-repair-agent runs of 2026-11-22 also ran in
  parallel.
- **Token counts are estimates** made with `tiktoken`.

To run the baseline again for one repository:

```console
uv run repo-repair-agent <name> --baseline stakeholder --output results/stakeholder --allow-docker-pull
```
