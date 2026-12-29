# `bench/rebuild`

Pure-Blood standalone `--dev` rebuild benchmark over `bench/everyday/todobackend` (`http` + `sql.sqlite`).

It copies `bench/everyday/todobackend` and its required `pkg/` dependencies (excluding `pkg/http/h3` and `pkg/sql/pg`, matching CI) into a fresh `0700` scratch directory without modifying the checkout. The compiler store, caches, `HOME`, `XDG_CACHE_HOME`, and `TMPDIR` live outside the staged workspace, and all inherited `BLOOD_*` and `B2_*` variables are scrubbed except `BLOOD_STD_STORE` (overridable with `--std-store`).

## Usage

```sh
blood build --dev bench.rebuild.main -o /tmp/rebuild-bench
/tmp/rebuild-bench --blood /path/to/blood --std-store /path/to/std-store --jobs 8 --runs 5 --table --out /tmp/rebuild.json
```

Pass `--std-store 0` to stage `std/` into the temporary workspace instead of using a prebuilt standard-library store. Omit `--std-store` (with `BLOOD_STD_STORE` unset) to use the compiler's default store.

## Scenarios

| Scenario | Runs | Contract checked |
|---|---|---|
| `cold` | 1 | `artifact_hit == false`, `compiled > 0`; records `cold_sha256` |
| `noop` | `--runs` | same `-o`, `artifact_hit == true`, `compiled == 0`, SHA-256 matches `cold` |
| `noop_newout` | `--runs` | fresh `-o`, `artifact_hit == false`, `compiled == 0`, `emit_hits > 0`, `emit_misses == 0`, SHA-256 matches `cold` |
| `edit_main` | `--runs` | distinct 1-line edit in `bench/everyday/todobackend/main.blood`, `compiled >= 1`, SHA-256 differs from `cold` |
| `revert_main` | 1 | restores `main.blood`, `compiled == 0`, `emit_misses == 0`, SHA-256 matches `cold` |
| `edit_dep` | `--runs` | distinct 1-line edit in `pkg/bsqlite/schema/ddl.blood`, `compiled >= 1`, SHA-256 differs from `cold` |
| `revert_dep` | 1 | restores `ddl.blood`, `compiled == 0`, `emit_misses == 0`, SHA-256 matches `cold` |

Between `cold` and `noop`, the runner sleeps `--settle-ms` (default `2000`), runs one untimed warmup of `noop` and `noop_newout`, and sleeps `--settle-ms` again so filesystem stat marks settle. Every timed invocation passes `--self-profile-json` with stdout and stderr redirected to files inside the scratch directory. Exit codes: `0` on success, `1` on runtime or build error, `2` on invalid flags, `3` on a parity or cache-contract mismatch.
