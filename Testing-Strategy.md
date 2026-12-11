# Testing-Strategy

fiscalclock's results are checked by several independent methods whose expected values never come from fiscalclock itself. This page lists every method, whether it runs today, and what is planned before 1.0.

Last reviewed: 8 Dec 2026, against `main` at commit `e67b0a8` (after 0.3.0).

The rules behind this page are in [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) ("Correctness workflow"). The workflows are [`ci.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/ci.yml), [`docs.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/docs.yml), [`fuzz.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/fuzz.yml) and [`release.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/release.yml). Plans marked **ADR-0040** come from [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track), which the maintainer accepted on 11 Dec 2026: they are gate items from the release each names.

People use fiscalclock's results for financial reporting dates, so the defect that matters most is a wrong date that looks right. No coverage figure, case count or fuzzing time on this page proves that results are correct. They show where tests are missing or how hard a method has looked.

## Status words

- **Done:** runs in CI (on pull requests, on a schedule or on release) and fails the run when it finds a problem. Written down but not run is not Done.
- **In progress:** partly runs in CI; the gap is named.
- **Not started:** planned, nothing runs.
- **Blocked:** waits on something named.
- **Not applicable:** judged not worth doing, with the reason.

## Summary

| Method | Status | Runs | Planned next |
| --- | --- | --- | --- |
| Conformance vectors (oracle, cited, spec, errors, pandas) | Done | Every pull request, Rust, Python, JavaScript | Vectors for every 0.4–0.7 operation (Gates E to H) |
| Generator drift check | Done | Every pull request (`docs.yml`) | None |
| Cross-binding byte identity (14 transcripts) | Done | Every pull request | `TZ` and `LANG` transcript (ADR-0040, 0.4) |
| Unit and boundary tests (Rust) | Done | Every pull request | Range-operation and CLI boundaries (0.4) |
| Unit tests (Python, JavaScript) | Done | Every pull request | None |
| Differential test against the day-walking reference | Done | Every pull request, release build | `dimension` and range operations (0.4) |
| Differential test against pandas `FY5253` | Done | Every pull request (the `pandas` vector group) | None |
| Differential test against `fiscalyear` 0.4.0 | Not started | | 0.5 (Gate F item 5) |
| Second implementation (ThreeTen-Extra) | Not started | | 1.0 |
| Property tests (Rust) | In progress | Every pull request, fixed counts | Deep profile (ADR-0040, 0.4) |
| Property tests (Python, JavaScript) | Not started | | ADR-0040, 0.5 |
| Metamorphic tests | In progress | Some as example tests | Generated forms (ADR-0040, 0.4) |
| Coverage measurement | Not started | | ADR-0040, 0.4 |
| Fuzzing | In progress | One minute per target on every pull request; long runs by hand | New targets per release; kept corpus (ADR-0040) |
| Mutation testing | Not started | | Weekly from 0.4 (ADR-0039); gate from 0.5 (ADR-0040) |
| Bounded proofs (Kani) | Not started | | Weekly from 0.4 (ADR-0039); `date.rs` gate from 0.5 (ADR-0040) |
| Concurrency (free-threaded CPython) | Not started | | ADR-0040, 0.4 |
| Soak and memory | Not started | | ADR-0040, 0.6 |
| Benchmarks | Not started | | 0.4 (ADR-0039); thresholds 0.6 (ADR-0040) |
| Compatibility matrix | Done | Every pull request and every release | `TZ` and `LANG` (ADR-0040, 0.4) |
| Regression replay | In progress | proptest file for one test file; vectors never change without an issue | Every property file; previous release's vectors in CI (ADR-0040, 0.4) |
| Timestamp rejection | Done | Every pull request | None |
| Claim verification script | Done | Every pull request (`docs.yml`) | None |
| Static analysis and supply chain | In progress | fmt, clippy, type checks, zizmor, Dependabot | cargo-semver-checks, cargo-deny, Scorecard (ADR-0039, 0.4) |

## What runs today

### Conformance vectors

[`conformance/vectors/`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/README.md) holds 454 JSON files with 12,202 cases (counted on 8 Dec 2026). The Rust, Python and JavaScript suites load the same files.

| Group | Files | Cases | Source of expected values |
| --- | --- | --- | --- |
| `oracle` | 104 | 5,458 | Generators in [`conformance/generators/`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/generators/README.md), written with the Python standard library, not importing fiscalclock. The ISO vector uses `date.isocalendar()`. |
| `pandas` | 168 | 6,384 | pandas' `FY5253` offset, through [`pandas_vectors.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/generators/pandas_vectors.py) with pandas 3.0.6. |
| `cited` | 17 | 130 | A published source quoted verbatim: NRF, Apple, Vishay, Costco, Kroger, Care.com, the Japanese era calendar and Indian filers. |
| `errors` | 160 | 207 | Definitions and arguments that must fail with a given code and path. |
| `spec` | 5 | 23 | Worked examples from the spec. |

Cases per operation: `period` 7,144, `locate` 3,606, `validate` 454, `parse` 302, `format` 242, `shift` 208, `children` 94, `parent` 62, `dimension` 42, `years` 41, `dimension_csv` 7, `explain` 0. `explain` has no vector because its `rule` and `result` wording is not part of the API ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#operations)).

The `verification` job in `docs.yml` regenerates the `oracle` and `pandas` groups and fails if they differ from the committed files.

### Unit and boundary tests

`crates/core/tests/` has about 150 Rust tests besides the properties. The boundaries that matter here are already covered:

- The ends of the supported range ([ADR-0018](ADR-0018-supported-date-range)): `known_values.rs` checks that years touching 0001-01-01 or 9999-12-31 are `OUT_OF_RANGE`, and `json_api.rs` checks `locate` of 0001-01-01 and 9999-12-31, a year 10000, a year beyond `i32`, the last year ending on 9999-12-30, and history regimes at both ends.
- `shift` with `n` of `i64::MAX` and `i64::MIN` and every level (`json_api.rs`).
- 400-year `dimension` ranges of 146,097 rows (`known_values.rs`).
- `century_pivot` presence and the two-digit pivot (`validation.rs`, `json_api.rs`).
- Every validation code, with its `path` (`validation.rs`, 45 tests; the `errors` vectors).
- Transitions of 119,928 months and 347,641 periods (`known_values.rs`), the largest the tests build.
- Duplicate keys and any input string returning JSON without a panic (`json_api.rs`).

Python ([`test_api.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/tests/test_api.py)) and JavaScript ([`api.test.js`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/test/api.test.js)) test the binding layer: type conversion, closed types and timestamp rejection.

### Differential tests

The core is compared with a slow reference in [`tests/reference/`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/reference/mod.rs) that walks the calendar one day at a time, for every day from 1900-01-01 to 2200-12-31:

| File | Calendars | Release-mode size |
| --- | --- | --- |
| [`differential.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/differential.rs) | Week-based and fixed-date | At least 600 definitions under each of `start`, `end`, `majority` |
| [`differential_history.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/differential_history.rs) | History entries, with and without transitions | At least 200 (Gate C) |
| `differential_table.rs`, `differential_stub.rs`, `differential_anchored.rs` | Table years, stub, anchored | Generated with a seeded generator |

The reference stays slow and shares no code with the core's boundary arithmetic (AGENTS.md, correctness rule 4). The independence risk is that the reference, the Python generators and the core were written by the same maintainer from the same spec, so a shared misreading of the spec would pass all three. The cited vectors (filings and NRF), the ISO oracle (`date.isocalendar()`) and pandas `FY5253`, which were not written for this project, are what reduce that risk today; `fiscalyear` (0.5) and ThreeTen-Extra (1.0) will reduce it further.

### Property tests

| File | Properties | Cases |
| --- | --- | --- |
| [`properties.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/properties.rs) | Nesting, tiling, contiguous years, `shift` round trip for `n` in −120..120, `parse(format(p))`, 364/371 days and 71 long years in 400 | 512 |
| [`properties_table.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/properties_table.rs) | Nesting and tiling, years equal to the listed ones, `shift` and parse round trips | 512 |
| [`properties_history.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/properties_history.rs) | The same across changes, `{yy_end}`, `locate` agreeing with `children` | 128 or 256 (an eighth in debug builds) |

Dates are drawn from 1900 to 2200. The 364/371 and 400-year properties apply only to rule-only week-based definitions.

Two gaps: the case counts are fixed in code, and an explicit count overrides `PROPTEST_CASES` ([proptest `Config`](https://docs.rs/proptest/latest/proptest/test_runner/struct.Config.html), version 1.12.0 as of 8 Dec 2026), so no deeper run is possible without a code change; and only `properties.rs` has a committed regression file, `properties.proptest-regressions`, because `properties_history.rs` builds its own `TestRunner`.

### Fuzzing

[`fuzz/`](https://github.com/Karthik-beta/fiscalclock/blob/main/fuzz/README.md) has three cargo-fuzz targets. `validate_json` and `parse_label` cover the definition and label parsers. `validate_structured` mutates vector definitions and also runs `locate`, `explain`, `period`, `format`, `shift`, `children`, `years` and `parse` on arguments taken from the input. No target calls `parent`, `dimension` or `dimension_csv`.

The `fuzz` job in `ci.yml` runs each target for one minute on every pull request that touches the packages. Long runs are started by hand with `fuzz.yml`; 48.19 CPU hours are logged with nothing found, 24.07 of them on the 0.3.0 code. The corpus is seeded from the vectors and is not committed; a long run uploads it as an artifact, but the next run does not start from it. A crash becomes a regression test in `crates/core/tests/` in the pull request that fixes it ([`fuzz/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/fuzz/README.md#run-it)).

### Compatibility matrix

| Surface | Tested on every pull request | Tested at release |
| --- | --- | --- |
| Rust | stable on Linux; MSRV 1.85 `check` and conformance ([ADR-0025](ADR-0025-minimum-supported-versions)); `wasm32-unknown-unknown` build | `cargo package` |
| Python | CPython 3.10 and 3.14 on Linux, macOS and Windows; 3.14t on Linux | abi3 and `cp314t` wheels for 7 targets ([ADR-0011](ADR-0011-pyo3-maturin-abi3-and-free-threaded-wheels)); smoke tests on Linux x86_64 and arm64, macOS arm64 and x86_64, Windows, Alpine and the sdist |
| JavaScript | Node.js 22 and 26 on Linux, macOS and Windows | npm tarball on Node.js 22 |
| Output | 14 transcripts identical to Rust's, byte for byte (`identical-output` job) | |

Deno, Bun and further wheel platforms are after 1.0 on the [Roadmap](Roadmap#after-10).

### Other checks that run

- Timestamp rejection in each binding (Gate B item 5).
- [`verify_claims.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/verification/README.md) reproduces the date-arithmetic claims in the research documents.
- Static analysis: `cargo fmt`, clippy with `-D warnings`, `cargo doc` with `-D warnings`, the binding type checks in strict mode and [`check_binding_types.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/scripts/check_binding_types.py), zizmor, Markdown lint, cspell, lychee, yamllint, schema checks of the GitHub forms; Dependabot; actions pinned to commit SHAs.

## Gap table

Rows are the operations in [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#operations) and the planned ones. **Y** means a test of that kind runs in CI today; **P** means partly (the note says how); **N** means none. "Unit" counts Rust tests and vectors; "Compat." means the result is compared across the 14 transcripts. Nothing has mutation, concurrency or soak tests today, so those columns are left out of the existing rows.

| Operation | Unit | Property | Differential | Metamorphic | Fuzz | Compat. | Main gap |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `validate`, canonical form, `calendar_id` | Y | P (generated definitions only as inputs) | P (history validation against the reference) | P (one example test of key order, whitespace and idempotence) | Y | Y | Canonical form as a property over generated definitions |
| `locate` | Y | Y | Y | N (400-year shift) | Y | Y | 400-year shift of results |
| `period` | Y | P (through `children`) | P | N | Y | Y | None material |
| `shift` | Y (`i64` limits) | Y (round trip) | P | N (`shift(a)` then `shift(b)` equals `shift(a+b)`) | Y | Y | Composition |
| `parent` | Y | Y (nesting) | P | N | N | Y | Fuzz |
| `children` | Y | Y (tiling) | P | N | Y | Y | None material |
| `years` | Y | P (contiguous) | P (history) | N (`years` agrees with `locate` on each first day) | Y | Y | `years` against `locate` |
| `format`, `parse` | Y | Y (round trip) | P | N | Y | Y | Non-NFC and very long templates in the fuzz inputs |
| `dimension` | Y (400-year range) | N | N | N (each row equals `locate`) | N | Y | Rows against `locate`; fuzz |
| `dimension_csv` | Y | N | N | P (one example against `dimension`) | N | Y | CSV against `dimension` for generated ranges |
| `explain` | Y (no panic, one step per level) | N | N | N | Y | Y | Not applicable beyond no-panic: wording is not API |
| Error codes | Y (every validation code with path; argument codes in `json_api.rs`) | N | N | N | Y (shape only) | Y | None material |
| 0.4: new columns, range operations, CLI exports | N | N | N | N | N | N | All (planned) |
| 0.5: MCP tools, `describe`, `infer`, `fiscalyear` module | N | N | N | N | N | N | All (planned) |
| 0.7: `comparable`, `equivalent_day`, `map`, `split`, `allocate`, bulk paths | N | N | N | N | N | N | All (planned) |
| Python free-threaded wheel | Y (single thread) | N | n/a | n/a | N | Y | Concurrency |

Coverage of `crates/core/src` is not measured in CI. A local run on 8 Dec 2026 is recorded under [Coverage](#coverage) below.

## Methods

Each method lists its objective, why fiscalclock needs it, modules, tasks, tool and alternatives, dependencies, acceptance criteria, CI placement, complexity (S, M or L) and whether it blocks a release. Tool versions were read on 8 Dec 2026 from each tool's registry page.

### A. Unit and boundary tests

- **Status:** Done for the existing operations.
- **Objective:** every edge of the supported range, of each period level and of each argument limit has an exact expected result.
- **Why:** off-by-one errors at year ends and range ends give dates that look right.
- **What exists:** see [Unit and boundary tests](#unit-and-boundary-tests). Year 0 and negative years are outside the range, so `OUT_OF_RANGE` is the expected result and is tested.
- **Tasks:** for each 0.4–0.7 operation, the first and last valid argument and one past each: range operations over the first and last fiscal year in range, an empty range, and trailing N where N reaches past 0001-01-02; `dimension` and `years` at their 146,097-day and 10,000-year limits and one past; CLI arguments at the same limits.
- **Tool:** the existing Rust tests and vectors. No new tool.
- **Acceptance:** an `errors` vector or Rust test per new limit; vectors for every new operation (Gates E to H, already on the Roadmap).
- **CI:** every pull request. **Complexity:** S per operation. **Blocks a release:** yes, through the existing gate items.

### B. Property-based testing

- **Status:** In progress (Rust only, fixed counts).
- **Objective:** laws that hold for every valid definition and date are checked on generated inputs, in every language.
- **Why:** vectors check chosen points; properties search the space between them.
- **Modules:** all of `crates/core`; the Python and JavaScript bindings.
- **Tasks:**
  1. (0.4) Let every property file read its case count from one place: `ProptestConfig::default().cases` times a fixed multiplier for the file, so that `PROPTEST_CASES` sets the deep profile. Give `properties_history.rs` a regression file by using the `proptest!` macro or setting `source_file` and `failure_persistence`.
  2. (0.4) A weekly `deep-properties` workflow at 100 times the pull-request counts (ADR-0040).
  3. (0.4) Properties for range operations: the periods returned for a range tile it; trailing N periods are contiguous and end where the anchor period ends; each new dimension column agrees with `locate`, `children` and the period lengths.
  4. (0.5) Hypothesis (Python) and fast-check (JavaScript) suites with generated definitions, not only the vectors: `parse(format(p))` and `shift` round trips through each binding's typed API, and each binding's `*_json` output equal to the Rust core's for the same input. The last property needs the core in the test process; the binding can be compared with its own `call_json`, or with a Rust-generated transcript of the same generated cases.
  5. (0.7) Proration: shares sum to exactly 1; allocated amounts sum to the input; already Gate H item 1.
- **Tools:**
  - [proptest](https://docs.rs/proptest/latest/proptest/) 1.12.0, already a dev-dependency.
  - [Hypothesis](https://hypothesis.readthedocs.io/en/latest/reference/api.html) 6.170.33. Its default database is `.hypothesis/examples` in the working directory; whether to commit it or cache it between CI runs is **not confirmed** from its documentation, which could not be read on 8 Dec 2026. Plan: keep failing examples as explicit `@example` decorators in the test file, which needs no database, and cache `.hypothesis/` between scheduled runs.
  - [fast-check](https://fast-check.dev/docs/api/interfaces/Parameters/) 4.11.0: `numRuns` defaults to 100; a failure prints a `seed` and `path` that replay it.
  - Alternative: drive the bindings with the Rust proptest generator through transcripts only. Cheaper, but it never exercises the bindings' typed APIs with inputs the vectors lack.
- **Dependencies:** Hypothesis and fast-check are new dev-dependencies of the bindings and need the maintainer's agreement first.
- **Acceptance:** PR profile passes in the `rust`, `python` and `js` jobs; deep profile passes weekly; every property file replays its regressions.
- **CI:** PR (current counts); weekly (deep); release candidate (deep). **Complexity:** M. **Blocks a release:** deep profile from Gate E; binding properties from Gate F (ADR-0040).

### C. Coverage-guided fuzzing

- **Status:** In progress.
- **Objective:** no input to any public surface panics, hangs, allocates without bound or returns an error without a code.
- **Why:** definitions and labels come from users and, from 0.5, from AI agents through MCP.
- **Tasks and targets**, each with the property it must hold:

| Release | Target | Property |
| --- | --- | --- |
| 0.4 | `operations` (extends `validate_structured`) | `parent`, `dimension` and `dimension_csv` added; each output is JSON with codes; `dimension_csv` equals the CSV of `dimension` |
| 0.4 | `ranges` | Range operations and the new columns: no panic; the returned periods tile the range |
| 0.4 | `cli_args` | The CLI's argument parser: no panic; an error names its argument. The CLI's CSV, Parquet and SQL exports, run on fuzzed ranges, have the same rows as `dimension` |
| 0.5 | `mcp_tools` | Each MCP tool's input: no panic, output validates against its output schema |
| 0.5 | `describe`, `infer` | No panic; bounded time (`-timeout=10`); output validates against its schema |
| 0.7 | `amounts` | `split` and `allocate` with zero, negative, very large and very small amounts and every basis: no panic; allocations sum to the input |
| 0.7 | `map`, `comparable`, `equivalent_day` | No panic; `NO_COUNTERPART` rather than a guess |
| 0.7 | `bulk` | The Arrow and typed-array conversion code with malformed buffers, fuzzed in Rust where the conversion is written in Rust |

- **Input shapes to add** to the structured generators: deeply nested and very large JSON, duplicate keys, non-NFC Unicode and very long templates, numbers at the limits of JSON doubles and `i64`. Structure-aware generation can use the [`arbitrary`](https://docs.rs/arbitrary/latest/arbitrary/) crate, a dependency of the fuzz crate only (which is outside the workspace), or the existing hand-written mutator in `fuzz/src/`.
- **Corpus:** keep it between runs by restoring the last run's uploaded corpus artifact at the start of `fuzz.yml`, and minimise it with `cargo fuzz cmin` ([cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) 0.13.2). It stays uncommitted; the vectors stay its seeds.
- **Schedule:** add a weekly schedule to `fuzz.yml` (for example 60 minutes per target), in addition to the hand-started release-candidate run, which keeps counting toward the gate.
- **Binding-boundary fuzzing:**
  - [Atheris](https://github.com/google/atheris) 3.1.0 supports Python 3.11 to 3.14 and ships only manylinux x86_64 wheels.
  - [Jazzer.js](https://github.com/CodeIntelligenceTesting/jazzer.js) 4.0.0 was active as of 8 Dec 2026.
  - Neither is worth adding now. The bindings pass strings to the core's JSON API, which the Rust targets already fuzz, and their own code is type conversion that Hypothesis and fast-check (B) reach with less machinery.
  - Revisit if a binding gains parsing logic of its own.
- **Acceptance:** Gate E item 7 (ADR-0040): each target at least 8 CPU hours on the release candidate, 24 in total, nothing found, no open reproducible crash.
- **CI:** PR (one minute per target, as now; about 1 minute more per new target); weekly; release candidate. **Complexity:** M per release. **Blocks a release:** yes, from Gate E (ADR-0040); from Gate H under ADR-0039 alone.

### D. Mutation testing

- **Status:** Not started.
- **Objective:** show that the tests fail when the code that computes boundaries is changed.
- **Why:** a test suite can execute a line without checking its result; a mutant that survives marks that gap.
- **Modules, in order of risk:** `timeline.rs` and `calendar.rs` (boundary arithmetic), `date.rs` (civil date arithmetic), `definition.rs` (validation), `label.rs` (parsing and formatting). Then `json.rs`, `dimension.rs`, `error.rs`, `strict.rs`, `explain.rs`.
- **Tasks:**
  1. (0.4) A weekly and release-candidate workflow running [cargo-mutants](https://mutants.rs/) 27.1.0 on `crates/core`, split with `--shard k/n` ([shards](https://mutants.rs/shards.html)), uploading `mutants.out`.
  2. (0.4) Baseline run; triage every missed mutant into a new test or an entry in `.cargo/mutants.toml` (`exclude_re`, [filtering](https://mutants.rs/filter_mutants.html)) with a comment giving the reason it is equivalent.
  3. (0.4) On pull requests, run only mutants in the changed lines with `--in-diff` ([in-diff](https://mutants.rs/in-diff.html)), reported but not failing at first; its documentation says this is "not a substitute for a full test run".
  4. (0.5) Gate: cargo-mutants exits 0 on the five boundary modules. It has no score threshold; any missed mutant exits with code 2 ([exit codes](https://mutants.rs/exit-codes.html)), so "every viable mutant caught or listed as equivalent" is its native pass rule (ADR-0040).
  5. (0.8) The same for every module.
- **Note on the baseline:** the differential tests run an eighth of their definitions in debug builds; mutation runs should use the release profile so that the full differential test sees each mutant, and their time measured.
- **Alternative:** a percentage score (rejected in ADR-0040: hides missed mutants in critical modules behind caught ones elsewhere, and needs a script).
- **Acceptance:** see Gates F and I (ADR-0040).
- **CI:** weekly; release candidate; `--in-diff` on pull requests. **Complexity:** L for the first triage, S after. **Blocks a release:** from Gate F (ADR-0040); never under ADR-0039 alone.

### E. Differential testing

- **Status:** Done for the reference and pandas; Not started for `fiscalyear` and ThreeTen-Extra.

| Oracle | Status | Can check | Cannot check |
| --- | --- | --- | --- |
| Day-walking reference | Done | `locate` and years for every day 1900–2200, every year type | Anything the maintainer misread in the spec, since it was written from the same reading |
| Python generators | Done | Week-based, fixed-date, history, table, stub, anchored, eras, errors | Same independence limit |
| `date.isocalendar()` | Done | ISO week years 1600–2399 | Other week rules |
| pandas `FY5253` | Done | Week-based year bounds | Periods, quarters, labels, fixed-date years |
| `fiscalyear` 0.4.0 | Not started (0.5) | Fixed-date years and quarters, its year-numbering choice | What it does not model, to be listed from its documentation when the module is built |
| ThreeTen-Extra `AccountingChronology` | Not started (1.0) | Week-based years with a leap week | Labels and anything it does not model; the semantic differences must be listed with the 1.0 work |

- **Tasks:** (0.4) run the reference against `dimension` rows and range operations; (0.5) the `fiscalyear` module tested against `fiscalyear` itself (Gate F item 5); (1.0) ThreeTen-Extra in CI, already on the Roadmap.
- **Independence:** cited vectors from filings, NRF, `date.isocalendar()` and pandas are the checks not written from the maintainer's reading of the spec; each new cited filing in the registry (0.5) adds one.
- **Complexity:** M. **Blocks a release:** yes, through Gates B to F and 1.0.

### F. Metamorphic testing

A metamorphic test checks a relation between two runs, so it needs no expected value.

| Relation | Status | Plan |
| --- | --- | --- |
| Reordering keys or adding whitespace does not change `calendar_id`; canonicalising twice equals once | In progress: one example in `validation.rs` | (0.4) Property over generated definitions with shuffled keys and random whitespace |
| For rule-only definitions, moving a date by 146,097 days moves every result by exactly 400 years | Not started | (0.4) Property, rule-only definitions only (AGENTS.md, correctness rule 3) |
| `shift(a)` then `shift(b)` equals `shift(a+b)` within range | Not started | (0.4) Property |
| Each `dimension` row agrees with `locate`; `dimension_csv` agrees with `dimension`; the CLI export agrees with both | In progress: CSV against rows for one example | (0.4) Property over generated ranges; the CLI part with Gate E item 3 |
| `years` agrees with `locate` on each year's first day | Not started | (0.4) Property |
| A range operation on two adjacent ranges, joined, equals the operation on the whole range | Not started | (0.4) Property for the range operations |
| Splitting an amount over a period equals the sum of splitting it over its children | Not started | (0.7) Property, with the rounding rule the proration ADR sets |

- **Complexity:** S each. **CI:** with the properties (B). **Blocks a release:** through Gate E (ADR-0040 deep profile).

### G. Stress, load and soak

- **Status:** Not started. fiscalclock is pure and has no I/O, so soak testing means memory stability in the bindings, not uptime.
- **Tasks:**
  1. (0.4) `dimension` over the whole supported range in 400-year windows, in the weekly job.
  2. (0.4) Validation time for the largest definitions the tests build (the 119,928-month transition, and the largest `table` the spec allows), reported by the benchmark job.
  3. (0.6) A soak script per binding: one million calls of each operation; WebAssembly linear memory (`memory.buffer.byteLength`) and Python reference counts and `tracemalloc` totals compared after 10,000 and 1,000,000 calls.
- **Acceptance:** Gate G (ADR-0040): no growth between 10,000 and 1,000,000 calls after warm-up. The 0.4 benchmark job (ADR-0039) gets thresholds, not a second job.
- **CI:** weekly; release candidate. **Complexity:** M. **Blocks a release:** from Gate G (ADR-0040).

### H. Concurrency

- **Status:** Not started.
- Design rule 3 and [ADR-0017](ADR-0017-pure-deterministic-core) leave the core no shared mutable state, so the core needs no concurrency requirement of its own.
- The real risk is the free-threaded wheel ([ADR-0011](ADR-0011-pyo3-maturin-abi3-and-free-threaded-wheels)). The Python class is `#[pyclass(frozen)]` and the module is `gil_used = false` ([`lib.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/src/lib.rs)). The [PyO3 free-threading guide](https://pyo3.rs/latest/free-threading.html) (PyO3 0.30.1) covers runtime borrow errors on mutable classes; whether PyO3 requires `Sync` for a frozen class at compile time is **not confirmed** here.
- **Tasks:**
  1. (0.4) A test that builds a few calendars, then calls every operation from 16 threads at once on the shared objects, with a barrier so that the calls overlap, and compares every result with a single-threaded run. Run it in the `python` job on 3.14t.
  2. (0.4) A compile-time assertion in `crates/core/tests/` that `FiscalCalendar`, `Period`, `Location`, `Date` and the error type are `Send` and `Sync`, in the form the [Rust API guidelines](https://rust-lang.github.io/api-guidelines/interoperability.html) (C-SEND-SYNC) show.
- **Tool:** the standard library (`threading`, `concurrent.futures`). [pytest-run-parallel](https://py-free-threading.github.io/testing/) is an alternative, but the guide itself says it cannot find issues in a library's own data structures used across threads, and the project uses `unittest`.
- **Acceptance:** Gate E item 4 (ADR-0040). **CI:** every pull request (a few seconds). **Complexity:** S. **Blocks a release:** from Gate E (ADR-0040).

### I. Compatibility

- **Status:** Done (see the [matrix](#compatibility-matrix)).
- **Task (0.4):** the core reads no clock and no environment, so time zone and locale must not change any output. Run the Rust and Python conformance suites once with `TZ=Pacific/Kiritimati` and `LANG=tr_TR.UTF-8` (a far time zone and a locale with unusual case rules) and compare the transcripts with the default run.
- **Acceptance:** Gate E item 5 (ADR-0040). **CI:** every pull request, about 1 minute. **Complexity:** S. **Blocks a release:** from Gate E (ADR-0040).

### J. Regression

- **Status:** In progress.
- **Exists:** vectors change only with a linked issue; fuzz crashes become tests; `properties.proptest-regressions` replays automatically ([proptest failure persistence](https://proptest-rs.github.io/proptest/proptest/failure-persistence.html)).
- **Tasks:**
  1. (0.4) A regression file for every property file (B).
  2. (0.4) A `previous-release` job on release candidates and weekly: check out the last tag's `conformance/vectors/`, run them against the new core, and fail on any difference not listed in the changelog with its issue. Gate D item 3 did this by hand.
  3. (0.4) Convention: every `type: bug` fix names its issue in the test that reproduces it (a comment `// issue #N`, or the vector's `source`), and the pull request template asks for it.
  4. (0.5) Failing Hypothesis and fast-check examples become explicit `@example` decorators or `examples` entries in the test file.
- **Acceptance:** Gate E item 6 (ADR-0040). **Complexity:** S. **Blocks a release:** from Gate E (ADR-0040).

### K. Static analysis and supply chain

- **Status:** In progress. cargo-semver-checks ([0.52.0](https://github.com/obi1kenobi/cargo-semver-checks)), cargo-deny ([0.22.3](https://embarkstudios.github.io/cargo-deny/)) and Scorecard come in 0.4 (ADR-0039).
- **Evaluated:**
  - [clippy::pedantic](https://doc.rust-lang.org/clippy/usage.html) is allow-by-default, and its documentation says it may have "intentional false positives". Do not enable the group. Enable, one at a time, the pedantic lints that guard arithmetic, `cast_possible_truncation`, `cast_sign_loss` and `cast_possible_wrap`, with a `#[allow]` and a reason at each accepted site. Worth it for date arithmetic.
  - [cargo-machete](https://github.com/bnjbvr/cargo-machete) 0.10.1 calls itself imprecise. The core has three dependencies, all used. Not worth it.
  - [cargo-udeps](https://github.com/est31/cargo-udeps) 0.1.61 needs nightly. Not worth it, for the same reason.
  - [ruff](https://docs.astral.sh/ruff/) 0.17.6 and mypy 2.4.1 on `bindings/python/python/fiscalclock/__init__.py` and the scripts: the wrapper is small and its typed stub is already checked through `typecheck/usage.py`. Worth adding `mypy --strict` on the wrapper itself (cheap, mypy is already pinned in CI). Ruff is optional.
  - [knip](https://knip.dev/) 6.53.0 finds unused exports in TypeScript. The TypeScript layer has three files, so not worth it before 1.0.
- **Rule:** no existing lint or check is weakened to make a new one pass.
- **Complexity:** S. **Blocks a release:** cargo-semver-checks and cargo-deny from Gate E (ADR-0039).

## Coverage

- **Status:** Not started in CI.
- **Objective:** find code in `crates/core/src` that no test reaches.
- **Tool:** [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) 0.9.4 measures line and region coverage on stable Rust; branch coverage is "optional and requires nightly", and `--fail-under-lines` and `--fail-under-regions` fail a run below a percentage. Alternative: cargo-tarpaulin (not evaluated).
- **Local baseline, 8 Dec 2026:** `cargo llvm-cov -p fiscalclock --locked --summary-only` (cargo-llvm-cov 0.9.1, debug profile, so the differential tests ran an eighth of their definitions) over `crates/core/src` at commit `e67b0a8`, on Windows 11:

  | File | Regions | Lines |
  | --- | --- | --- |
  | `timeline.rs` | 99.57% | 99.46% |
  | `dimension.rs` | 99.32% | 100.00% |
  | `calendar.rs` | 98.52% | 98.48% |
  | `label.rs` | 97.52% | 98.47% |
  | `definition.rs` | 95.58% | 96.38% |
  | `json.rs` | 93.75% | 93.79% |
  | `date.rs` | 92.06% | 93.02% |
  | `strict.rs` | 83.64% | 86.00% |
  | `error.rs` | 70.21% | 81.11% |
  | `explain.rs` | 63.95% | 66.67% |
  | **Total** | **94.44%** (289 of 5,195 missed) | **95.20%** (205 of 4,274 missed) |

  The boundary modules are near full coverage, so mutation testing (D), not coverage, is the better measure of their tests. `explain.rs` is the lowest: a third of its lines run in no test, and which explanations those lines produce has not been examined. `error.rs` and `strict.rs` hold error paths that only fuzzing reaches today. If the floor were set from this run it would be 94% of regions and 95% of lines; Gate E sets it from the 0.4.0 release candidate on Linux instead.
- **Tasks:** (0.4) a `coverage` job on Linux that runs cargo-llvm-cov on `crates/core`, reports per-file figures, and fails below the floor; branch coverage on the weekly nightly run, reported only.
- **Acceptance:** Gate E item 1 (ADR-0040): the floor is the 0.4.0 release candidate's figure rounded down to a whole percentage point; it may rise, and lowering it needs an ADR.
- **CI:** every pull request that touches the packages. **Complexity:** S. **Blocks a release:** from Gate E (ADR-0040).

## Bounded proofs

- **Status:** Not started. ADR-0039 runs [Kani](https://model-checking.github.io/kani/) weekly from 0.4, not as a gate item.
- **Feasible harnesses:** `date.rs` has no loops. For every year, month and day in the supported range: `civil_from_days(days_from_civil(y, m, d))` returns `(y, m, d)`; `checked_add_days` never overflows and returns `None` exactly outside the range; `weekday` matches the day count modulo 7. Harnesses for `timeline.rs` would need loop bounds over whole calendars and are not planned.
- **Tool:** kani-verifier 0.68.0, which installs on Linux and macOS; Windows needs a build from source, so it runs only in CI. The GitHub action is `model-checking/kani-github-action`.
- **Blocks a release:** the `date.rs` harnesses from Gate F (ADR-0040).

## CI placement

| When | Runs | Time added by ADR-0040 (estimate, to be measured in 0.4) |
| --- | --- | --- |
| Every pull request | Unit tests, vectors, PR-profile properties, identical output, one-minute fuzz smoke, lint, types; added: coverage, concurrency test, `TZ` and `LANG` run, `Send`/`Sync` assertion, `--in-diff` mutants (reported only), one minute per new fuzz target | About 3 to 5 minutes, in parallel jobs |
| Weekly | Added: deep properties, fuzz (about 60 minutes per target), full mutation run, Kani, `dimension` over the whole range, soak, benchmark trend, previous release's vectors, Scorecard | Several hours of runner time; none on the pull-request path |
| Release candidate | Everything above, plus the gate's fuzz hours, the full mutation run on the gated modules, the release smoke matrix, cargo-semver-checks and cargo-deny | The 0.3.0 fuzz run took about 2 hours of wall time per target on 4 cores, in parallel |

## Not applicable

| Method | Why |
| --- | --- |
| Concurrency tests of the Rust core | No shared mutable state by design rule 3; the `Send` and `Sync` assertion is enough. |
| Load or uptime testing | No server and no I/O; the MCP server (0.5) is a thin wrapper and is tested as a function. |
| Atheris and Jazzer.js | The bindings call the core's JSON API, which cargo-fuzz already fuzzes; see [C](#c-coverage-guided-fuzzing). |
| Kani for `timeline.rs` and `calendar.rs` | Proofs would need unbounded loops over calendars; the differential test and mutation testing cover them. |
| cargo-machete, cargo-udeps, knip | Too few dependencies and exports to repay the noise. |
| Time-zone handling tests beyond `TZ` | The API accepts civil dates only ([ADR-0006](ADR-0006-civil-dates-only)). |
| Deno, Bun, more wheel platforms | After 1.0 on the Roadmap. |

## Order of work

1. (0.4) Read `PROPTEST_CASES` in every property file and give each a regression file; add the weekly deep profile.
2. (0.4) The `coverage` job, the `Send`/`Sync` assertion, the free-threaded concurrency test and the `TZ`/`LANG` run: small, and each closes a gap that exists today.
3. (0.4) The `previous-release` job, replacing Gate D's hand check.
4. (0.4) Fuzz `parent`, `dimension` and `dimension_csv`; then the range-operation and CLI targets as those land; restore the corpus between runs and add the weekly schedule.
5. (0.4) Metamorphic properties for canonical form, 400-year shift, `shift` composition, `dimension` against `locate` and `years` against `locate`.
6. (0.4) The cargo-mutants baseline and its triage; `--in-diff` on pull requests.
7. (0.5) Hypothesis and fast-check, after the maintainer agrees to the dev-dependencies; Kani for `date.rs`; the mutation gate.
8. (0.6) Soak tests and benchmark thresholds.
9. (0.7) Properties and fuzz targets for each new operation as it lands.
10. (0.8) The mutation gate for every module.

## Issues to open

Not opened; listed for the maintainer to decide:

- Property case counts ignore `PROPTEST_CASES`; `properties_history.rs` has no regression file (area: testing).
- Measure and gate coverage of `crates/core` (area: testing, ADR-0040).
- Free-threaded concurrency test for the Python package (area: bindings-python).
- `Send` and `Sync` compile-time assertion for the core's public types (area: core).
- `TZ` and `LANG` transcript test (area: testing).
- Run the previous release's vectors in CI (area: testing).
- Fuzz `parent`, `dimension` and `dimension_csv`; keep the corpus; weekly fuzz schedule (area: testing).
- Metamorphic properties (area: testing).
- cargo-mutants baseline and triage (area: testing; ADR-0039 already plans the weekly run).
- Hypothesis and fast-check suites (area: bindings-python, bindings-js; needs dev-dependency agreement).
- Kani harnesses for `date.rs` (area: core).
- Soak tests for the bindings (area: bindings-python, bindings-js).

## Links

- [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track) (Proposed), [ADR-0039](ADR-0039-interoperability-release-and-quality-track), [ADR-0006](ADR-0006-civil-dates-only), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0018](ADR-0018-supported-date-range), [ADR-0019](ADR-0019-cross-language-conformance-by-json)
- [Roadmap](Roadmap), [Risks](Risks), [Architecture](Architecture#cross-binding-identity), [Evidence](Evidence)

<!-- cspell:ignore proptest mutants Kani Atheris Jazzer knip udeps tarpaulin Kiritimati tracemalloc cmin pyclass pymodule -->
