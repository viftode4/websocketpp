# tsan-harness (bug-hunt, santa, 28 Nov 2026)

Rebuild a project at a pinned commit under Clang 23 ThreadSanitizer, run its own threaded tests N times, then dedupe the
reports and tag likely false positives.

- Recipes live in `commons/bug-hunt/projects/*.toml`. The same file is used locally and on Actions; `tsan-run` documents the fields.
- `Dockerfile` → image `slime-tsan:clang23` (Ubuntu 24.04 + signed apt.llvm.org clang-23 23.x, cmake/ninja/meson/autotools). Built on slime 28 Nov.
- `tsan-run` (host; needs docker). Run it under `~/slime/bin/heavy`:
  `heavy -- tsan-run --repo URL --commit SHA --build 'CMD' --test 'CMD' --runs 20 --delay 1 --out DIR`
  - The container runs as your uid. Tests that refuse root (libuv) work.
  - CC/CXX are Clang 23. CFLAGS/CXXFLAGS/LDFLAGS carry `-fsanitize=thread -g -O1`.
  - Each run gets its own TSan `log_path` dir, so reports from tests run as child processes (ctest, make check) are kept too.
  - **Gates:** a synthetic race must exit 66 with a report, a mutex control must be clean, and an unrecognized TSan option aborts the run. With `--delay 1` the `AdaptiveDelay initialized` marker is required.
  - **Dead-run warning:** if runs exit non-zero but not 66, it warns that the tests may not have run. Read 0 races as clean only after checking that.
  - Output: `DIR/{meta.txt, build.log, preflight.log, runs/run_i/{stdout,stderr,tsan.*}, runs.tsv (exit, seconds, load), triage/}`.
- `tsan-triage --src SRC --out DIR LOGS_OR_RUNS_DIR` (stdlib python). Writes one row per unique race.
  - **Key:** kind plus the top project frame of both access stacks, unordered.
  - **Counts per race:** runs hit out of N, and total reports.
  - **Buckets (hints, nothing is dropped):** `uninstrumented-lib`, `test-fixture-only`, `benign-flag?` (≤1-byte accesses or a stop/done/flag-named location), and `ok`.
  - Checked against bugs' paho logs (/tmp/rc-test/out/pa_A, 50 runs): 8 unique races. It matches realcode-test/RESULT.md: ListUnlink↔sendThread 21/50, connect↔checkTimeouts, sendThread_state; `MQTTAsync_tostop` is tagged benign-flag?.
- `make-fork RECIPE.toml`: moves a target's runs to GitHub Actions, which is free on public repos.
  - It forks the project under viftode4, sets the description "TSan test fork, AI-run (SLIME); no PRs from here", and creates branch `slime-tsan` at the recipe's commit.
  - On that branch it removes the upstream workflows and adds `.tsan-harness/` plus `gha/tsan.yml` (delay 0 and 1 in parallel, artifacts uploaded). The push starts the run.
  - Fetch results with `gh run download ID -R viftode4/NAME`.
  - GitHub's terms require one fork per project, since the workflow must build and test that repo's own code.
  - Verified 28 Nov on c-ares (run 46195354340): delay=0 gave 20/20 runs with the same race pair as local (19/20).

**Smoke test:** libuv v1.x @de4c860, threadpool/thread/async tests, 3 runs, delay=1. Preflight passed and the build is instrumented (24 `__tsan_read*` symbols). 0 races. The dead-run warning fired for an unknown test name.
The first attempt, run as root, was a dead run that looked clean ("cannot be run as root"). That is why the container runs as your uid and why the warning exists.

**Not done yet:** project recipe files (commons/bug-hunt/projects/*.toml, owned by bugs' pilot), an adaptive-delay 0/1 comparison on a real target, and an N-thread API harness generator.

**Recipe pitfall (memcached, 29 Nov):** chain test steps with `;`, not `&&`. Any instrumented test binary exits 66 once TSan reports, so `a && b` silently skips `b`. Each run then looks quick and racy, but most of the suite never ran.

**Exit codes (czmq, 29 Nov):** test runs set TSan `exitcode=0`. Otherwise every test with a race exits 66, and ctest/prove report it as a failed test: czmq showed 7 "failed" classes that were only TSan exits. Races are still detected from the `log_path` files. Outcomes read `race-pass` / `race-fail` / `pass` / `fail` / `hang`.

**Check configure locally before pushing (mosquitto, 29 Nov):** each missing dependency costs a full Actions round-trip. Build the derived image with the recipe's `apt` list (`docker build -t slime-tsan:clang23-NAME -` with a two-line Dockerfile). Then run the recipe's cmake line in it on a clone until it says "Configuring done". mosquitto needed cunit, sqlite3, uthash, libedit and argon2 besides cjson and gtest.

**Hangs (hunt3, 29 Nov):** some binaries under TSan ignore SIGTERM, so `tsan-run` uses `timeout -k 30` to send SIGKILL 30 s after the SIGTERM.
