# 🥪 The Jaffle Shop 🦘

_powered by the dbt Fusion engine_

Welcome! This is a sandbox project for exploring the basic functionality of Fusion. It's based on a fictional restaurant called the Jaffle Shop that serves [jaffles](https://en.wikipedia.org/wiki/Pie_iron).

To get started:
1. Set up your database connection in `~/.dbt/profiles.yml`. If you got here by running `dbt init`, you should already be good to go.
2. Run `dbt build`. That's it!

> [!NOTE]
> If you're brand-new to dbt, we recommend starting with the [dbt Learn](https://learn.getdbt.com/) platform. It's a free, interactive way to learn dbt, and it's a great way to get started if you're new to the tool.

## Python models (POC)

`models/marts/py_orders.py` is a Python model on DuckDB. It builds a table from `stg_orders`;
`models/marts/py_orders_count.sql` reads that table and
`tests/assert_py_orders_matches_stg_orders.sql` checks the row counts match.
`models/marts/py_raw_orders.py` reads the `raw_orders` source instead of a ref, checked by
`tests/assert_py_raw_orders_matches_source.sql`.

### Setup

```
just py-env   # once: _test-project/project/.venv with polars + pyarrow + duckdb (needs uv)
just dev      # build the binary, then dbt build
```

`profiles.yml` sets `python_executable: .venv/Scripts/python.exe` (relative to this folder,
Windows layout). Without it, dbt looks at the active environment (`VIRTUAL_ENV`,
`CONDA_PREFIX`), then `PATH`. The interpreter needs Python 3.10+ and `duckdb` 1.0+;
`dbt debug` reports which one it found.

### What runs

Python models run on upstream dbt's own DuckDB support (dbt-labs/dbt#14514). Loom adds no code
for them.

1. dbt starts a worker process in the chosen interpreter and sends it the model.
2. The worker asks dbt for each `dbt.ref()` / `dbt.source()`; dbt copies the relation to Parquet
   and the worker reads it.
3. The dbt-duckdb macros write the result through a stand-in connection, so the table is
   created by dbt, in the materialization's transaction. The macros are unchanged.

What the model prints goes to the dbt log. A Python error shows up with its traceback.

Still to come: R models.

### Dev gotcha: stale `target/` after a worktree is deleted

In debug builds `rust-embed` reads its assets (typecheck builtins, macros) from the source folder
baked in at compile time. If a cached crate was compiled from a worktree that no longer exists,
`dbt` panics in `typemeta.rs` (`called Option::unwrap() on a None value`) on any model. Fix:
`cargo clean -p minijinja-typecheck-builtins` then rebuild.
