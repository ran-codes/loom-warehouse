# dbt v2 engine (open source): agent instructions

These instructions are for coding agents (Codex CLI, Claude Code, etc).

Paths in this file and in `.agents/` are relative to the directory containing this file.

<!-- CORE-RULES:START -->

## Scope

- This repo is a fork of dbt OSS that tracks `dbt-labs/dbt` main; syncs bring upstream in (see `CONTRIBUTING.md`). dbt supports many adapters; Loom Warehouse supports only DuckDB.
- Adapter changes go only to the DuckDB adapter (e.g. the `DuckDB` arms in `dbt-adapter`, `dbt_macro_assets/dbt-duckdb/`). Leave every other adapter as forked.

## Core rules

- Follow existing code style and patterns in the given crate/module.
- Keep changes minimal and focused to the task at hand.
- Prefer simple, readable code over clever or complex solutions.
- Never run blanket `cargo` commands without `-p <crate>` unless explicitly asked.
- Avoid full builds and full test runs during iteration; keep commands scoped and fast.
- Avoid context pollution: keep passing output quiet, prefer LLM-friendly JSONL output and short excerpts, and keep failure output complete.
- The hard rules for logging and printing, error codes, changelog entries and feature flags are skills: `logging-and-printing`, `error-codes`, `changelog-entry`, `feature-flags`. Load the matching skill from `.agents/skills/` before you write that kind of code.

## Names and repositories

- **v1** is dbt Core 1.x, the Python engine. Its code is on the `1.*.latest` branches of `dbt-labs/dbt`.
- **v1 adapters** are the Python adapters: `dbt-labs/dbt-adapters` (Snowflake, BigQuery, Redshift and others) and `databricks/dbt-databricks`.
- **v2** is the dbt Fusion engine (dbt 2.x), written in Rust: this code. v1 is the reference for its behavior, except where v2 differs on purpose.
- `dbt-labs/dbt` (named `dbt-labs/dbt-core` before) is the public repository. Its `main` branch is the open-source part of v2. Issues for both engines are filed there. `dbt-labs/dbt-fusion` is archived.

<!-- CORE-RULES:END -->

## Hard rules

Each row is a hard rule. Its full text is the skill in `.agents/skills/<name>/SKILL.md`.

| Skill | The rule in one line | Load it when you |
| --- | --- | --- |
| `logging-and-printing` | No `tracing` event or span macros and no `println!`-family macros. Use the emit helpers. | add or change a log line, a print, a tracing event or a span |
| `error-codes` | No `ErrorCode::Generic` in new code. `ErrorCode::Unexpected` only for a broken internal invariant. Each new warning gets its own code. | return or construct an error with a code, add a warning, or add a compatibility probe |
| `changelog-entry` | Create changelog entries with `changie new`. Never write the YAML by hand. | need a changelog entry |
| `feature-flags` | Declare flags in the flag catalog. No new environment-variable toggles. | add, graduate, remove or read a feature flag or behavior flag |

## Skills

Skills live in `.agents/skills/`; `.claude/skills` points to the same directory. Each `SKILL.md` starts with a description that says when to use it. If your agent does not list skills by itself, list that directory at the start of a task.

## Where To Look Next (Task-Specific)

- Respect author preferences (optional/local): `AGENTS.local.md`
- Contribution process for people: `CONTRIBUTING.md`
- When writing, running or recording adapter record/replay tests (end-to-end tests against a warehouse): `crates/dbt-sa-adapter-tests/README.md`
- Always check for nested `AGENTS.md` files in subdirectories you modify
- If context is not enough, try reading repo overview / architecture as last resort: `README.md`

## Just Recipes

Run from the repo root. `just` with no args lists them.

| Recipe | Use it when |
|---|---|
| `just preview` | Live-preview the Loom Warehouse docs site (`docusaurus/`, Docusaurus) at `localhost:3000/loom-warehouse/`. Installs deps via pnpm first. **"start preview", "start docs", "docs dev", "preview the docs" all mean this.** |
| `just build` | Compile the debug `dbt` binary (timed; logs one JSON record to `docs/build-times/`) |
| `just dev` | `just build`, then `dbt deps` + `dbt build` on `_test-project/` |
| `just prewarm` | `just build -NoLog` + the `dbt-sa-cli` test binaries. The post-checkout hook runs it in the background for every new worktree (~10 min, `target/prewarm.log`); you rarely run it by hand |
| `just check [crate]` | `cargo fmt --check` + `cargo clippy -D warnings`. Default: every crate changed vs main; name one to narrow. Compiles to type-check only; ~7s when nothing changed |
| `just test [crate]` | `cargo nextest run`. Default: every crate changed vs main; name one to narrow. ~3s when nothing changed |
| `just gate [crate]` | The local gate before pushing: fmt + clippy + nextest across the whole workspace — what CI runs. ~3 min. Name a crate to run the same steps on it alone |
| `just dbt <args>` | Run the already-built debug binary on the test project, no compile (e.g. `just dbt run`) |
| `just py-env` | (Re)create the venv Python models run in (`_test-project/project/.venv`, polars + pyarrow + duckdb) |
| `just clean` | Delete test project outputs (target, logs, dbt_packages, external data files) |

`just preview` is a long-running dev server — start it in the background.

Each worktree has its own `target/`; nothing is shared between worktrees (see `_test-project/tools/just.md`). A new worktree is prewarmed by `.githooks/post-checkout`, which each clone enables once with `git config core.hooksPath .githooks`. It runs at below-normal priority; set `LOOM_NO_PREWARM=1` when running `git worktree add` to skip it.

## Test Suite

Not testing suite for this repo right now. do not run tests in dev-log.