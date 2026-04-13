# LLM CLI Benchmark Harness With Side-by-Side Timing Table

## Summary
Build a greenfield Python benchmark program that runs the same hidden-test coding task through both `claude` and `codex` CLIs, with unsafe non-interactive execution enabled, and reports side-by-side results for speed, accuracy, and native token usage when available.

The benchmark matrix is:
- `claude-opus-4-6` with `--effort max`
- `gpt-5.4` through Codex with reasoning effort `xhigh`
- `claude-sonnet-4-6`
- `gpt-5.3` through Codex

Each model runs 3 times. The main deliverable is a comparison summary table showing per-model timing and pass results side by side.

## Key Changes
- Create a Python entrypoint, likely `benchmark.py`, plus a small fixture layout for:
  - shared benchmark prompt
  - starter files copied into a temp workspace
  - hidden tests
  - JSON results artifact
- Use one deterministic Python coding task:
  - single-file implementation
  - no third-party dependencies
  - hidden tests determine binary pass/fail
  - same prompt and same timeout for every model
- Run every attempt in a fresh temp workspace:
  - copy starter files in
  - invoke one CLI with the common prompt
  - let the agent edit only that temp workspace
  - run hidden tests after the CLI exits
- Capture normalized run data:
  - model name
  - pair grouping
  - run index
  - start/end timestamps
  - wall-clock duration
  - CLI exit code
  - timeout flag
  - pass/fail
  - tests passed / total
  - native input/output/total tokens if exposed
  - failure category
- Use unsafe non-interactive CLI invocations:
  - Claude: `claude -p --output-format json --no-session-persistence --dangerously-skip-permissions --model <model> --effort <level>`
  - Codex: `codex exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox --sandbox danger-full-access --json -m <model> -c model_reasoning_effort="<level>"`

## Output / Reporting
- Print a per-run table with one row per execution:
  - model
  - run
  - duration
  - pass/fail
  - tests passed
  - native total tokens
  - failure reason
- Print a final side-by-side summary table with one row per model:
  - Model
  - Family Pair
  - Runs
  - Pass Rate
  - Median Time (s)
  - Fastest Time (s)
  - Slowest Time (s)
  - Avg Time (s)
  - Native Input Tokens
  - Native Output Tokens
  - Native Total Tokens
  - Tokens per Passed Run
  - Result
- Print pairwise summaries for:
  - `Opus 4.6 vs GPT-5.4`
  - `Sonnet 4.6 vs GPT-5.3`
- Each pairwise summary should state:
  - which model was faster by median runtime
  - which model was more accurate by pass rate
  - which model was more token-efficient when native totals exist
  - whether speed and accuracy favored the same model

## Public Interfaces
- Command-line arguments:
  - `--runs-per-model` default `3`
  - `--timeout-seconds` default `300`
  - `--output-json <path>`
  - `--keep-workspaces`
  - `--models` optional override list
- Default behavior:
  - run all four models
  - aggregate results after all runs finish
  - always include failed models in the final table
  - show `N/A` for missing native token fields instead of estimating

## Test Plan
- Unit-test result parsing for Claude JSON output
- Unit-test result parsing for Codex JSONL/event output
- Unit-test timeout and failure classification
- Unit-test aggregation for median/avg/min/max timing
- Unit-test final summary rendering when:
  - all runs pass
  - some runs fail
  - all runs fail
  - token telemetry is missing
- Run one manual end-to-end smoke test on a single model to verify temp workspace creation, prompt execution, hidden test evaluation, and table output

## Assumptions
- The workspace is fully greenfield.
- Binary pass/fail is the only accuracy score in v1.
- Median runtime is the primary speed metric.
- Token efficiency uses only native CLI telemetry and does not estimate tokens.
- If Codex rejects `model_reasoning_effort="xhigh"` for `gpt-5.4`, the harness should fail fast with a clear configuration error instead of silently downgrading.
