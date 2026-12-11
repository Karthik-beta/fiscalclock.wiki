# ADR-0040: Add adversarial testing to the quality track, and make mutation testing a gate item

From 0.4.0, the quality track adds the tests that find wrong answers that look right: measured coverage of `crates/core`, property tests in Python and JavaScript, a deep property profile, fuzz targets for every new input surface, metamorphic tests, a concurrency test for the free-threaded wheels, a time-zone and locale test, soak tests of the bindings, and mutation testing that becomes a gate item for the modules that compute boundaries. It amends [ADR-0039](ADR-0039-interoperability-release-and-quality-track), which says that cargo-mutants is not a gate item.

Last reviewed: 8 Dec 2026

## Status

**Accepted** on 11 Dec 2026 by the maintainer ([issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174)); proposed on 8 Dec 2026. Its 0.4 items are tracked in [issue #180](https://github.com/Karthik-beta/fiscalclock/issues/180). It changes gates on the [Roadmap](Roadmap), which needs an ADR ([ADR-0001](ADR-0001-record-architecture-decisions)). It amends [ADR-0039](ADR-0039-interoperability-release-and-quality-track) and does not replace it: ADR-0039's phases, themes, quality checks and gate items stay as they are, and this ADR adds to them and changes one sentence, "cargo-mutants and Kani … are not gate items", for cargo-mutants only.

The audit behind it is on the [Testing-Strategy](Testing-Strategy) page.

Discussion: the Design decisions category of Discussions does not exist yet, and no issue is linked yet ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).

## Context

People use fiscalclock's results for financial reporting dates. A wrong date that looks plausible is worse than an error, because nobody notices it. The [Testing-Strategy](Testing-Strategy) audit of `main` at commit `e67b0a8` (8 Dec 2026) found that the existing tests are strong where they exist:

- 12,202 conformance cases in 454 files, run in Rust, Python and JavaScript, compared byte for byte across 14 transcripts.
- A day-walking reference compared with the core for every day from 1900-01-01 to 2200-12-31, for plain, history, table, stub and anchored calendars.
- proptest properties for tiling, nesting, round trips and the 364/371-day and 71-in-400 rules.
- pandas `FY5253` as a second independent oracle (the `pandas` vector group, 6,384 cases).
- Three cargo-fuzz targets with 48.19 CPU hours logged and nothing found.

It also found these gaps on `main`:

1. **No coverage is measured.** No workflow runs [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) or an equivalent, so nobody knows which lines of `crates/core` no test reaches. A local run on 8 Dec 2026 measured 94.44% of regions and 95.20% of lines, with `explain.rs` at 66.67% of lines and `error.rs` at 81.11% ([Testing-Strategy](Testing-Strategy#coverage)).
2. **No mutation testing runs.** Nothing shows that the tests fail when a boundary computation is wrong by one day, which is the defect this library most needs to catch.
3. **Property tests run only in Rust**, and only with fixed case counts. `properties.rs` and `properties_table.rs` set `cases: 512` in code, and `properties_history.rs` sets 128 or 256 in its own runner. An explicit count overrides the `PROPTEST_CASES` environment variable that [proptest's `Config`](https://docs.rs/proptest/latest/proptest/test_runner/struct.Config.html) reads for its default, so a deeper run needs a code change. `properties_history.rs` builds its own `TestRunner`, and no regression file exists for it.
4. **Fuzzing covers the definition and label parsers.** `validate_structured` also runs `locate`, `explain`, `period`, `format`, `shift`, `children`, `years` and `parse` on fuzzed arguments, but no target calls `parent`, `dimension` or `dimension_csv`, and none is planned for the CLI (0.4), the MCP tools, `describe` and `infer` (0.5), or `split`, `allocate`, `map` and the bulk paths (0.7). The corpus is not kept between runs, and long runs are started by hand.
5. **The free-threaded wheel is tested only single-threaded.** The `python` job runs the unit tests on CPython 3.14t on Linux, but no test calls the package from several threads at once. The [free-threading testing guide](https://py-free-threading.github.io/testing/) says that tools which rerun existing tests in threads "cannot discover issues from multithreaded use of data structures defined by your library", so a purpose-written test is needed.
6. **Nothing tests the bindings over many calls.** No test measures WebAssembly memory growth or Python reference leaks over a million calls.
7. **Some planned checks have no schedule.** Hypothesis and fast-check properties are named in the research proposal; running the previous release's vectors against the new core was done by hand for Gate D; the time-zone and locale independence that [ADR-0017](ADR-0017-pure-deterministic-core) implies is not tested.

ADR-0039 runs cargo-mutants and Kani weekly or on release candidates and files what they find as issues, because they are slow. That keeps mutation results out of every gate. The maintainer asked on 8 Dec 2026 for mutation testing to be part of the pre-release quality gate.

## Decision drivers

- A defect that changes a date for a valid input must be caught before release, by a check whose expected values do not come from fiscalclock.
- Every new gate item is measurable, names the job or file that proves it, and has a number set from a measured baseline, not chosen in advance.
- No number is presented as proof of correctness. Coverage and mutation scores show where tests are missing; they do not show that results are right.
- Pull-request CI stays fast. Slow checks run on a schedule or on release candidates.
- `crates/core` gains no dependency. New tools are CI tools or dev-dependencies of the bindings, each agreed with the maintainer first.
- No existing gate item or rule is weakened.

## Considered options

### Option 1: Keep ADR-0039's quality track as it is

Pros:

- No change to the Roadmap or the milestones.
- No new CI time.

Cons:

- Gaps 1 to 7 above stay open until someone files them.
- Surviving mutants are filed as issues with no rule that they are resolved before a release, so a release can ship with boundary code that no test checks.

### Option 2: Add the tests, keep mutation testing out of the gates

Pros:

- Most of the value: coverage, binding properties, new fuzz targets and the concurrency test catch defects early.
- No gate depends on a slow, sometimes noisy tool.

Cons:

- The maintainer's request is not met.
- Mutation results remain advisory, so their triage can slip from release to release.

### Option 3: Add the tests, and gate on a mutation score percentage for all of `crates/core`

Pros:

- One simple number.

Cons:

- cargo-mutants has no score threshold: its [CI guidance](https://mutants.rs/ci.html) fails a run on any missed mutant (exit code 2, [exit codes](https://mutants.rs/exit-codes.html)), so a percentage needs a script around it.
- A percentage over the whole crate lets a missed mutant in `timeline.rs` hide behind caught mutants in `explain.rs`, whose English wording the API does not fix.
- No baseline exists, so any percentage chosen now would be a guess.

### Option 4: Add the tests, and gate on full triage of mutants in the boundary modules (chosen)

Every viable mutant in the modules that compute or validate boundaries is either caught by a test or listed as equivalent, with a reason, in a committed file. The run passes when cargo-mutants exits with 0 on those modules after the listed equivalents are excluded.

Pros:

- Uses cargo-mutants' own pass rule, with no script around it.
- Targets the code where a missed mutant means a possibly wrong date.
- The equivalence list is reviewable: each entry says why the mutant cannot change a result.
- The threshold is set by the baseline run in 0.4, not before it.

Cons:

- The first triage may be large; its size is unknown until the 0.4 baseline run.
- An equivalence list can be abused to hide a real gap; review of each entry is the only guard.
- Full runs are slow, so the gate is checked on release candidates, not on every pull request.

## Decision

**Option 4.** The quality track gains the items below. Each item, once added, is a gate item for its release and every later one, as in ADR-0039.

| Release | Checks added |
| --- | --- |
| 0.4 | Coverage of `crates/core` measured with cargo-llvm-cov on every pull request, failing below a floor set from the 0.4 baseline; a weekly deep property profile; proptest regression files for every property test; a compile-time `Send` and `Sync` assertion for the public types; a free-threaded concurrency test; a `TZ` and `LANG` transcript test; the previous release's vectors run against the new core in CI; fuzz targets for `parent`, `dimension`, range operations and the CLI's arguments; metamorphic tests for canonical form, 400-year shift, `shift` composition and `dimension` against `locate`; the cargo-mutants baseline run, triaged |
| 0.5 | Mutation gate for `date.rs`, `timeline.rs`, `calendar.rs`, `definition.rs` and `label.rs`; Hypothesis and fast-check properties for the bindings; Kani proofs for `date.rs`; fuzz targets for the MCP tools, `describe` and `infer`; the fuzz corpus kept between runs |
| 0.6 | Soak tests of the bindings with memory thresholds; benchmark regression thresholds set from 0.4 and 0.5's measured spread |
| 0.7 | Properties and fuzz targets for `split`, `allocate`, `map`, `comparable`, `equivalent_day` and the bulk paths |
| 0.8 | Mutation gate for every module of `crates/core` |

The fuzz run that ADR-0039 adds at 0.7 moves to 0.4, because 0.4 adds new input surfaces (the CLI's arguments and the range operations), and is stated per target (Gate items below).

**Gate items added.** Each gate still ends with "All earlier gate checks still pass".

- **Gate E (0.4):**
  1. The `coverage` job reports line and region coverage of `crates/core/src` and fails below the floor. The floor is the baseline measured on the 0.4.0 release candidate, rounded down to a whole percentage point, and it may be raised but not lowered without an ADR.
  2. The `deep-properties` workflow runs every property test at 100 times its pull-request case count, weekly, and its last run before the tag passed.
  3. The cargo-mutants baseline run over `crates/core` is published, and every missed mutant is either killed by a new test or listed in `.cargo/mutants.toml` with a reason.
  4. The free-threaded concurrency test passes on CPython 3.14t.
  5. The `TZ` and `LANG` test produces transcripts identical to the default run.
  6. The previous release's conformance vectors pass against the new core, except cases listed in the changelog with the issue that changed them.
  7. Each fuzz target has run for at least 8 CPU hours on the release candidate, at least 24 in total, with no crash, hang or out-of-memory input, and no reproducible crash issue is open.
  8. No issue labelled both `type: bug` and `priority: p0` is open.
- **Gate F (0.5):** cargo-mutants exits with 0 on `date.rs`, `timeline.rs`, `calendar.rs`, `definition.rs` and `label.rs` on the release candidate; the Hypothesis and fast-check properties pass in the `python` and `js` jobs; the Kani harnesses pass.
- **Gate G (0.6):** the soak tests show no growth in WebAssembly linear memory or Python reference counts between 10,000 and 1,000,000 calls after warm-up; the benchmark job fails on a regression larger than the threshold set from the spread measured in 0.4 and 0.5.
- **Gate H (0.7):** the 0.7 operations' properties pass in Rust, Python and JavaScript, and their fuzz targets meet Gate E item 7.
- **Gate I (0.8):** cargo-mutants exits with 0 on every module of `crates/core` on the release candidate; every check in this ADR passed on the `1.0.0-rc` commit.

**Why these numbers:**

- *100 times the pull-request case count* is two orders of magnitude, the upper end of the range the maintainer asked for. It is a fixed multiple so that the profile grows with the tests. Its run time is measured in 0.4; if it does not fit the scheduled job's six-hour limit, the multiple is lowered by amending this ADR, not silently.
- *8 CPU hours per target, 24 in total* keeps Gate D's 24-hour precedent and stops new targets diluting it: the 0.3.0 run gave each of its three targets about 8 hours ([`fuzz/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/fuzz/README.md#cpu-hours-so-far)). The number has no statistical meaning; it is a minimum effort that has been affordable.
- *The coverage floor* is the measured baseline. It catches untested code being added; it does not say that tested code is right.
- *Mutation*: the pass rule is cargo-mutants' own. The five modules for Gate F compute dates, boundaries and validation; `json.rs`, `dimension.rs`, `explain.rs`, `error.rs` and `strict.rs` follow at Gate I.

Kani stays where ADR-0039 put it for every module but `date.rs`: weekly, not a gate item. Its harnesses for `date.rs` become a Gate F item because `date.rs` has no loops, so a bounded proof over every date in the supported range is feasible.

New dev-dependencies (Hypothesis for the Python tests, fast-check for the JavaScript tests) are added only after the maintainer agrees in the pull request that adds each one. No dependency is added to `crates/core`.

## Consequences

Good:

- A wrong boundary computation in the five core modules cannot reach a release without a test that fails, or a written reason why it cannot change a result.
- Each new input surface is fuzzed in the release that adds it, not three releases later.
- The free-threaded wheel's claim to be safe without the GIL is tested, not only inferred from design rule 3.
- The Testing-Strategy page can state what runs, with numbers measured on `main`.

Bad:

- More CI time: about 3 to 5 minutes more on each pull request that touches the packages (coverage, concurrency, `TZ` and `LANG`), and several hours a week of scheduled runs (deep properties, mutation, Kani, fuzz). The minutes are measured in 0.4 and recorded on the [Testing-Strategy](Testing-Strategy) page.
- The first mutation triage may delay 0.4.0 or 0.5.0; its size is unknown until the baseline run.
- The equivalence list and the coverage floor are new files a reviewer must check.
- The maintainer must add these items to the milestones of Phases 4 to 8.

## Links

- [Testing-Strategy](Testing-Strategy) (audit, methods and status)
- [Roadmap](Roadmap), [ADR-Index](ADR-Index), [Risks](Risks)
- Amends [ADR-0039](ADR-0039-interoperability-release-and-quality-track)
- Related: [ADR-0011](ADR-0011-pyo3-maturin-abi3-and-free-threaded-wheels), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0018](ADR-0018-supported-date-range), [ADR-0019](ADR-0019-cross-language-conformance-by-json), [ADR-0025](ADR-0025-minimum-supported-versions)

<!-- cspell:ignore Kani proptest mutants -->
