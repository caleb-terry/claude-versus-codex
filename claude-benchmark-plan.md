# Claude vs Codex CLI Benchmark

## Context

We want a **head-to-head, apples-to-apples** measurement of two coding-agent
CLIs on the same prompt:

- **Claude Code** (`claude`) running `claude-opus-4-6` at `--effort max` and
  `claude-sonnet-4-6` at `--effort max`
- **Codex** (`codex exec`) running `gpt-5.4` at `model_reasoning_effort=extra-high`
  and `gpt-5.3` at `model_reasoning_effort=extra-high`

Pairings to compare:
1. `claude-opus-4-6 (max)` ↔ `gpt-5.4 (extra-high)`
2. `claude-sonnet-4-6 (max)` ↔ `gpt-5.3 (extra-high)`

Three axes per run: **wall-clock latency**, **token usage** (input / output /
reasoning / total), and **accuracy** (fraction of a pinned pytest suite passing
against the model's generated solution). Each model runs the **same** prompt N=5
times in an isolated tempdir; we report mean ± stdev and a small Markdown
report.

The deliverable is a single self-contained Python program plus a frozen task
fixture; no external services, no LLM-as-judge, no dependence on this repo's
existing files.

---

## Deliverables

1. **`claude-benchmark-plan.md`** — this file (the plan itself, per user
   request).
2. **`benchmark.py`** — the runner.
3. **`task/`** — frozen task fixture:
   - `task/PROMPT.md` — the verbatim prompt sent to both CLIs.
   - `task/tests/test_solution.py` — pinned pytest suite the model's output is
     graded against (kept *out* of the model's working directory; copied in
     only after the model finishes).
4. **`results/`** — created at run time. Contains per-run JSON + a final
   `report.md`.

No other files. No package, no setup.py — just `python benchmark.py`.

---

## The benchmark task

A self-contained algorithmic problem with a hidden pytest suite. Picked so that:

- It's small enough to finish in 1–3 minutes per run.
- It has objective right/wrong answers (no stylistic judgment).
- It's hard enough that weaker effort levels actually fail some tests, so the
  benchmark can discriminate between models.
- It does **not** require network, external data, or non-stdlib deps.

**Task: implement an interval-merging + scheduling utility.**

`solution.py` must export:

```python
def merge_intervals(intervals: list[tuple[int, int]]) -> list[tuple[int, int]]: ...
def min_meeting_rooms(intervals: list[tuple[int, int]]) -> int: ...
def schedule_jobs(jobs: list[tuple[int, int, int]]) -> int: ...
    # jobs = [(start, end, profit), ...]; return max profit, no overlap
def interval_intersection(a: list[tuple[int,int]], b: list[tuple[int,int]]) -> list[tuple[int,int]]: ...
```

Pinned pytest suite covers ~20 cases including: empties, singletons, fully
overlapping, touching-but-not-overlapping (`[1,2]` + `[2,3]`), reverse-sorted
input, large random fuzz, the classic weighted-interval-scheduling DP edge
cases, and one adversarial case per function. Score = `passed / total`.

The prompt is identical for every run and tells the model:

- Where to write `solution.py` (cwd).
- The exact function signatures.
- That it will be graded by a hidden pytest suite (so don't hard-code
  obvious-test cases).
- Not to run any network commands.
- Not to install packages.
- To finish by exiting cleanly (no follow-up questions).

The hidden tests are **not** placed in the model's working directory before the
run — they're copied in by the harness *after* the CLI exits, and pytest is run
out-of-process. This prevents the model from reading the test file and
gaming it.

---

## CLI invocations

Both CLIs are launched in a fresh `tempfile.mkdtemp()` with `cwd=` set, with
`--dangerously-…` flags so no permission prompts ever appear. We capture
stdout/stderr, exit code, and wall time via `time.monotonic()` around
`subprocess.run`.

### Claude Code

```
claude -p "$(cat task/PROMPT.md)" \
  --model claude-opus-4-6 \
  --effort max \
  --dangerously-skip-permissions \
  --output-format json \
  --no-session-persistence
```

`--output-format json` emits a single JSON object on stdout containing the
final assistant text plus a `usage` block (`input_tokens`, `output_tokens`,
`cache_creation_input_tokens`, `cache_read_input_tokens`). We parse this
directly. Same command for `claude-sonnet-4-6`.

### Codex

```
codex exec "$(cat task/PROMPT.md)" \
  -m gpt-5.4 \
  -c model_reasoning_effort=extra-high \
  --dangerously-bypass-approvals-and-sandbox \
  --skip-git-repo-check \
  --ephemeral \
  --json \
  -o last_message.txt \
  -C <tempdir>
```

`--json` streams JSONL events to stdout; the final `task_complete` /
`token_count` events carry usage. We parse line-by-line and keep the last
usage event. `--ephemeral` keeps the run from polluting `~/.codex/sessions`.
Same command for `gpt-5.3`.

---

## What we measure per run

Captured into `results/<model>__<run_idx>.json`:

```json
{
  "model": "claude-opus-4-6",
  "cli": "claude",
  "effort": "max",
  "run_idx": 3,
  "wall_seconds": 87.4,
  "exit_code": 0,
  "tokens": {
    "input": 1234,
    "output": 5678,
    "reasoning": 9012,
    "total": 15924
  },
  "tests": {
    "passed": 18,
    "failed": 2,
    "errors": 0,
    "total": 20,
    "score": 0.90
  },
  "solution_present": true,
  "stdout_path": "results/.../stdout.log",
  "stderr_path": "results/.../stderr.log"
}
```

`reasoning` is filled from whichever field the CLI exposes; if absent, it's
`null` and the report notes the gap rather than fabricating a value.

---

## Grading pipeline (per run)

1. `tmp = mkdtemp()`
2. Run CLI with `cwd=tmp`, capture wall time + stdout/stderr.
3. Parse usage from CLI output (Claude: single JSON; Codex: last usage event in
   JSONL stream).
4. Check `tmp/solution.py` exists. If missing → score = 0, mark
   `solution_present=False`, continue (don't crash the suite).
5. Copy `task/tests/test_solution.py` into `tmp/`.
6. Run `python -m pytest tmp/test_solution.py -q --json-report
   --json-report-file=tmp/report.json` in a subprocess with a 60s timeout.
   Use `pytest-json-report` if installed; otherwise fall back to parsing
   `pytest -q` exit summary line.
7. Record the result, delete `tmp`.

Subprocess timeout for the model itself: **300s**. A timeout is recorded as
`exit_code=-1`, score=0, and counted in the report.

---

## Concurrency & ordering

Runs are executed **sequentially** (not in parallel) so wall-time numbers
aren't contaminated by CPU/network contention. Order is interleaved across
models (round-robin), not blocked, so transient API slowness doesn't bias one
model. With N=5 and 4 models that's 20 runs total.

---

## Reporting

After all runs, `benchmark.py` writes `results/report.md` with two tables:

**Pairing 1: claude-opus-4-6 (max) vs gpt-5.4 (extra-high)**

| Metric            | claude-opus-4-6 | gpt-5.4 | Winner |
|-------------------|-----------------|---------|--------|
| Mean wall (s)     | …               | …       | …      |
| Stdev wall (s)    | …               | …       | —      |
| Mean total tokens | …               | …       | …      |
| Mean test score   | …               | …       | …      |
| Pass rate (=1.0)  | …/5             | …/5     | …      |

Same shape for pairing 2 (sonnet vs gpt-5.3). Plus a raw per-run appendix.

"Winner" is decided per row by simple comparison; ties marked `tie`. No
significance testing — N=5 is too small to claim statistical power and the
report says so explicitly in a one-line caveat.

---

## Setup / preconditions the harness checks at startup

Before any runs, `benchmark.py` does a preflight:

1. `claude --version` and `codex --version` both succeed.
2. `claude auth status` (or equivalent) and `codex` are logged in — if either
   fails, exit with a clear message rather than burning runs.
3. `python -c "import pytest"` succeeds. If `pytest_jsonreport` is missing,
   fall back to text parsing automatically.
4. `task/PROMPT.md` and `task/tests/test_solution.py` both exist.
5. Print the resolved CLI paths, model IDs, and effort levels so the user can
   eyeball the apples-to-apples claim before runs start.

---

## Files to create

- `claude-benchmark-plan.md` — this plan (already written).
- `benchmark.py` — runner. Single file. Stdlib + `pytest` only. ~300 lines.
- `task/PROMPT.md` — frozen prompt.
- `task/tests/test_solution.py` — hidden pytest suite (~20 cases).

That's it. No new directories beyond `task/` and `results/`.

---

## Verification

End-to-end smoke test before declaring done:

1. `python benchmark.py --dry-run` — runs preflight only, prints the exact
   commands it *would* execute for each model. Confirms flags, model IDs,
   and tempdir wiring without hitting the API.
2. `python benchmark.py --models claude-opus-4-6 --runs 1` — single live run
   against one model. Confirms: CLI launches, JSON parses, solution.py is
   written, pytest grades it, results JSON lands on disk.
3. `python benchmark.py --models gpt-5.4 --runs 1` — same for Codex side.
4. Inspect a results JSON to confirm token fields are populated (not all
   `null`) and `tests.score` is in `[0, 1]`.
5. Full run: `python benchmark.py` → 20 runs → `results/report.md` exists and
   both pairing tables are populated.

If step 4 shows `null` token fields, the fix is in the parser, not the runner —
re-run only step 2/3, not the full suite.

---

## Open risks (called out, not hidden)

- **`extra-high` reasoning level on Codex.** User confirmed Codex supports it.
  If the CLI rejects it at runtime, the harness fails fast in preflight (we
  do a 1-token "say hi" probe per model in `--dry-run`) rather than silently
  downgrading.
- **Token field naming drift.** Both CLIs may rename usage fields between
  versions. Parser is defensive: tries known keys, falls back to `null`,
  never crashes the run.
- **N=5 is small.** Report says so. If the user wants tighter bounds, bumping
  `--runs` is a one-line change.
- **Task may be too easy/hard.** If both models score 1.0 across the board,
  the benchmark only discriminates on speed/tokens, not accuracy. The chosen
  task (weighted interval scheduling + edge-case fuzz) is calibrated to be
  hard enough that medium-effort runs typically miss 1–3 cases, but if it
  turns out flat we'll add a second harder task in a follow-up rather than
  retrofitting this one.
