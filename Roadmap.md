# Roadmap

fiscalclock is built in ten phases, Phase 0 to Phase 9, and each of the first nine ends at a gate: a list of checks that must all pass before the next release is published. Each release from 0.2.0 has one theme. The gates measure correctness evidence, not feature counts. No dates are set.

Last reviewed: 23 Dec 2026

**Status of this page: Proposed.** The research proposal described six phases and five gates but did not include their content. The maintainer asked for this roadmap to be drafted so that 0.1.0 could be built and published, and it will be revised after 0.1.0 ships. Changes to a gate need an ADR (see [ADR-0001](ADR-0001-record-architecture-decisions)). [ADR-0031](ADR-0031-themed-releases) (Accepted by the maintainer on 15 Nov 2026) split the old Phase 2 into three themed releases, set Gate C, and moved the later phases back by two numbers. [ADR-0039](ADR-0039-interoperability-release-and-quality-track) (Accepted by the maintainer on 8 Dec 2026) ordered the releases from 0.4 for adoption, added 0.7 and 0.8, set Gates E to I, added a quality track, and moved the finance workflows and most integrations to 1.x releases. The research behind it is [Roadmap to 1.0: proposal](Roadmap-to-1.0-Proposal). [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track) (Accepted by the maintainer on 11 Dec 2026) adds adversarial testing to the quality track and gates E to I; its items are marked "Added by ADR-0040" below. [ADR-0041](ADR-0041-cross-language-contract) (Accepted by the maintainer on 11 Dec 2026, amended so that the C ABI and the C and C++ package come in 0.5 rather than 0.4) adds the bindings track and one item each to Gates E to I, marked "Added by ADR-0041" below. [ADR-0042](ADR-0042-dimension-columns-for-0-4), [ADR-0043](ADR-0043-range-operations) and [ADR-0044](ADR-0044-command-line-interface-and-export-formats) (Accepted by the maintainer on 11 Dec 2026) define the 0.4 features.

Each phase has a [milestone](https://github.com/Karthik-beta/fiscalclock/milestones) with the same title, whose description is this page's theme and closing gate. The milestones were retitled to match this page on 8 Dec 2026. Issues are tracked on the [fiscalclock Roadmap project](https://github.com/users/Karthik-beta/projects/6). As of 31 Oct 2026 the project is not yet public, so the project link works only for the maintainer. Terms follow the [Glossary](Glossary).

## Where things stand (19 Dec 2026)

- **Phase 0: Foundations is complete.** Every Gate A check passes on `main`, and the [Phase 0 tracking issue](https://github.com/Karthik-beta/fiscalclock/issues/1) and milestone are closed. The Vishay filing check ([#14](https://github.com/Karthik-beta/fiscalclock/issues/14)) moved to Phase 2, because its vector needs `stub`; since ADR-0031 it belongs to Phase 3.
- **Phase 1: v0.1 is complete.** Every Gate B check passes, and the [Phase 1 tracking issue](https://github.com/Karthik-beta/fiscalclock/issues/2) and milestone are closed. 0.1.0 was released on 31 Oct 2026 ([v0.1.0](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.1.0)) to crates.io, PyPI and npm, and all three registries now use trusted publishing.
- **Phase 2: v0.2 is complete.** 0.2.0 was released on 15 Nov 2026 ([v0.2.0](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.2.0)) to crates.io, PyPI and npm.
- **Phase 3: v0.3 is complete.** 0.3.0 was released on 6 Dec 2026 ([v0.3.0](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.3.0)) to crates.io, PyPI and npm. Gate D is met ([#91](https://github.com/Karthik-beta/fiscalclock/issues/91)):
  1. The cited vectors [`vishay-10q-quarter-ends`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/vishay-10q-quarter-ends.json), [`care-com-10q-rule-conflict`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/care-com-10q-rule-conflict.json) and [`japan-era-fiscal-years`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/japan-era-fiscal-years.json) pass in Rust, Python and JavaScript in the `ci` run on the release commit.
  2. [`fuzz.yml` run 47606242978](https://github.com/Karthik-beta/fiscalclock/actions/runs/47606242978) fuzzed the three targets for 24.07 CPU hours over the 0.3.0 code with nothing found, as recorded in [`fuzz/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/fuzz/README.md#cpu-hours-so-far).
  3. Every earlier gate check runs in `ci` and `docs`, which passed on the release commit. The `v0.2.0` tag's conformance vectors, run against the 0.3.0 core, pass 11,296 of 11,303 cases; the 7 that differ expect errors for features that 0.3.0 implements, as the [changelog](https://github.com/Karthik-beta/fiscalclock/blob/main/CHANGELOG.md) records.
- **Phase 4: v0.4 shipped.** [0.4.0](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.4.0) was released on 19 Dec 2026 to crates.io, PyPI and npm. [Gate E release evidence](#gate-e-release-evidence) records the checks, and the [Phase 4 milestone](https://github.com/Karthik-beta/fiscalclock/milestone/5) is closed.
- **Phase 5: v0.5 is next.** Its theme is agents and discovery. The C ABI and its C package are part of this phase ([ADR-0041](ADR-0041-cross-language-contract)). [ADR-0046](ADR-0046-scope-of-0-5) moves the Go and .NET packages and the definition registry to 0.6, so that 0.5 can be released sooner. See the [Phase 5 milestone](https://github.com/Karthik-beta/fiscalclock/milestone/7).

## Summary

| Phase | Release | Theme | Closing gate |
| --- | --- | --- | --- |
| Phase 0: Foundations | none | Repository, evidence, spec, conformance format | Gate A |
| Phase 1: v0.1 | 0.1.0 | Fixed-date and week-based years, labels, date dimension, explain; Rust, Python and npm packages | Gate B |
| Phase 2: v0.2 | 0.2.0 | Calendars that change: year-rule history with optional transition periods | Gate C |
| Phase 3: v0.3 | 0.3.0 | Irregular shapes: table years, `stub`, anchored periods, special periods, eras | Gate D |
| Phase 4: v0.4 | 0.4.0 | The calendar table everywhere: new dimension columns, range operations, the JSON Schema, the CLI exporting the dimension | Gate E |
| Phase 5: v0.5 | 0.5.0 | Agents and discovery: MCP server, `describe`, `infer`, the published schema, the `fiscalyear` compatibility module, the C ABI | Gate F |
| Phase 6: v0.6 | 0.6.0 | Where people already work: dbt package, warehouse and notebook recipes, conda-forge, pandas accessor, the registry and its contributions, Go and .NET packages, guides | Gate G |
| Phase 7: v0.7 | 0.7.0 | Comparisons and amounts: comparable periods, equivalent day, cross-calendar mapping, proration, bulk paths | Gate H |
| Phase 8: v0.8 | 0.8.0 | The 1.0 API review and a release candidate | Gate I |
| Phase 9: v1.0 | 1.0.0 | Stability: format freeze, second implementation in CI, complete documentation | none |
| after 1.0 | 1.x | Additions that need no format change: finance workflows, BI exports, ERP imports, the DuckDB extension | per release |

Each release from 0.4 also adds languages; see [The bindings track](#the-bindings-track).

## Phase 0: Foundations

Scope:

- Repository scaffolding, community files, issue and discussion forms, CI for documentation.
- `research/verification/`: a standard-library script that reproduces every date-arithmetic claim in the research documents.
- Spec version 1 for the parts implemented in 0.1.0 ([`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md), [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md)).
- The conformance vector format and independent vector generators.
- The wiki: Analysis, Evidence, PDR, ADRs.

**Gate A** (all must pass):

1. CI reruns `research/verification/verify_claims.py` and its output matches the committed output. **Met:** the `verification` job in [`docs.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/docs.yml).
2. Spec version 1 and API version 1 are merged on `main`. **Met:** [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md) and [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md).
3. The conformance vector format is merged, with independently generated vectors for week-based years, NRF 4-5-4, ISO 8601 week years and fixed-date years, and one error vector for every validation code in the catalogue. **Met:** [`conformance/`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/README.md) holds 112 files with 4,070 cases, including error vectors for all 19 validation codes; the same `verification` job checks the vectors against their generators.
4. Every ADR the 0.1.0 scope depends on has the status Accepted. **Met:** every ADR is Accepted; see [ADR-Index](ADR-Index). ADRs 0022, 0024 and 0027, which concern later releases, were also Accepted on 1 Nov 2026.
5. Documentation CI (Markdown lint, link check, British-English spelling, YAML and issue-form schema validation) passes on `main`. **Met:** `docs` run [41222104115](https://github.com/Karthik-beta/fiscalclock/actions/runs/41222104115) on 31 Oct 2026.

## Phase 1: v0.1

Scope (the 0.1.0 release):

- Year types `fixed_date` (with `short_month`) and `week_based` (with `edge` and `rule`).
- Subdivisions `calendar_months` (inside fixed-date years) and `week_pattern` with `extra_week.period` (inside week-based years).
- The `week` block with `contains_start` numbering.
- Naming schemes with `year_number` `start`, `end` or `majority`, `offset`, `century_pivot` and templates; several schemes per calendar.
- Whole-range validation with stable error codes and paths; canonical form and `calendar_id`.
- Operations: `validate`, `locate`, `period`, `shift`, `parent`, `children`, `years`, `format`, `parse`, `dimension`, `dimension_csv`, `explain`.
- Packages: the Rust crate, the Python package (abi3 wheels plus free-threaded CPython 3.14 wheels) and the npm package (WebAssembly), all at version 0.1.0.

Out of 0.1.0 scope, and rejected with `UNSUPPORTED_FEATURE` so that no definition is silently misread: `table` years, `anchored` subdivision, `stub`, special periods, `extra_week.standalone` and `by_year`, `first_full` week numbering, eras, and `exceptions`.

**Gate B** (all must pass before 0.1.0 is published):

1. Every conformance vector passes in Rust, Python and JavaScript, and the three packages return byte-identical JSON for every case. **Met:** the `rust`, `python`, `js` and `identical-output` jobs in [`ci.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/ci.yml); 14 transcripts compared (see [Architecture](Architecture#cross-binding-identity)).
2. The differential test against the slow reference implementation passes for every date from 1900-01-01 to 2200-12-31 across at least 200 generated definitions. **Met:** the `rust` job runs [`differential.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/differential.rs) in release mode, which asserts at least 600 definitions under each of three year-numbering rules.
3. Property tests pass: tiling, nesting, `shift(n).shift(-n)` round trips, `parse(format(p))` round trips, and for rule-only week-based definitions the 364/371-day and 71-in-400 properties. **Met:** the `rust` job runs [`properties.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/tests/properties.rs).
4. ISO 8601 oracle: week-based years starting on the Monday nearest 1 January match `date.isocalendar()` for every year from 1600 to 2399. **Met:** the vector [`iso-week-year.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/oracle/iso-week-year.json) locates 28 December and 4 January of every year from 1600 to 2399 against `date.isocalendar()`, in all three languages; check C15 compares the year bounds.
5. Each binding rejects timestamp inputs (Python `datetime.datetime`, JavaScript `Date`) with `TIMESTAMP_REJECTED`, proven by tests. **Met:** [`test_api.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/tests/test_api.py) and [`api.test.js`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/test/api.test.js), run by the `python` and `js` jobs.
6. Packages are built and published by the release workflow from a tagged commit, with build provenance attestations, and the published artefacts install and pass a smoke test on Linux, macOS and Windows. **Met:** release run [41227463510](https://github.com/Karthik-beta/fiscalclock/actions/runs/41227463510) built every artefact from tag `v0.1.0`, smoke-tested them on all three systems, attested their provenance and published to crates.io and PyPI. Its npm job failed on a path bug, so the same attested tarball was published by run [41228585052](https://github.com/Karthik-beta/fiscalclock/actions/runs/41228585052). On 31 Oct 2026 each package was installed from its registry and passed the smoke test.

## Phase 2: v0.2

Theme: calendars that change. Decided by [ADR-0031](ADR-0031-themed-releases); the format is [ADR-0032](ADR-0032-year-rule-history-and-transitions).

Scope:

- `exceptions.history`: entries that change the year rule and subdivision on a date, each with an optional transition period between the old and the new rule, and its own subdivision.
- The validation codes `EXCEPTIONS_OVERLAP` and `CHANGE_NOT_ON_BOUNDARY`, and transition checks under the existing codes.
- Year numbers that may skip only at a change, as Siemens Limited's do ([ADR-0032](ADR-0032-year-rule-history-and-transitions), amending [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)).
- The label placeholder `{yy_end}`.
- Every operation working across a change, with outputs in their 0.1.0 shape. Every definition that 0.1.0 accepts keeps its meaning, canonical form and `calendar_id`, and every successful output is byte-identical; definitions that 0.1.0 rejected may become valid, and some messages and hints change (reserved features name 0.3).

Everything else reserved in 0.1.0, `exceptions.overrides` included, stays rejected with `UNSUPPORTED_FEATURE`; only the release named in the hint changes.

**Gate C** (all must pass before 0.2.0 is published):

1. Cited conformance vectors pass in Rust, Python and JavaScript for the transition periods of Procter & Gamble Hygiene and Health Care (nine months, 1 July 2024 to 31 March 2025, "2024-25"), Siemens Limited (eighteen months, 1 October 2024 to 31 March 2026, six quarters, "FY 2024-26") and Linde India (fifteen months, 1 January 2022 to 31 March 2023, "2022-23"), each quoting its annual report ([`research/filers/`](https://github.com/Karthik-beta/fiscalclock/tree/main/research/filers)).
2. The independent generator in [`conformance/generators/`](https://github.com/Karthik-beta/fiscalclock/tree/main/conformance/generators) computes calendars with history and transitions without fiscalclock, and its vectors pass in all three languages.
3. The differential test against the day-walking reference implementation passes for every date from 1900-01-01 to 2200-12-31 across at least 200 generated definitions with history entries, with and without transitions.
4. Property tests pass for definitions with exceptions: tiling, nesting, `shift(n).shift(-n)` round trips and `parse(format(p))` round trips for periods whose index is below 100.
5. Every 0.1.0 conformance vector passes unchanged, and no `calendar_id` of a definition without exceptions changes.
6. All Gate B checks still pass.

## Phase 3: v0.3

Theme: irregular shapes ([ADR-0031](ADR-0031-themed-releases)).

Scope:

- `table` years and the `table` subdivision ([ADR-0022](ADR-0022-table-years-with-period-boundaries)). With them, `year_number: "table"` becomes `INVALID_VALUE`, as ADR-0022 decides.
- `stub` semantics ([ADR-0024](ADR-0024-stub-semantics)), the `anchored` subdivision (broadcast calendar) with `RULE_CONFLICT` ([ADR-0033](ADR-0033-anchored-subdivision-and-rule-conflict)), special periods ([ADR-0034](ADR-0034-special-periods)) and eras ([ADR-0037](ADR-0037-eras-and-templates-ambiguous)).

Not scheduled, for lack of a cited calendar or of a use: `extra_week.standalone` and `by_year` ([ADR-0035](ADR-0035-extra-week-standalone-and-by-year)), `first_full` week numbering ([ADR-0036](ADR-0036-first-full-week-numbering-deferred)) and `exceptions.overrides` ([ADR-0038](ADR-0038-exceptions-overrides-deferred)). `TEMPLATES_AMBIGUOUS` is not added to spec version 1, because it would reject definitions that 0.2.0 accepts ([ADR-0037](ADR-0037-eras-and-templates-ambiguous)).

**Gate D**:

1. Cited conformance vectors pass for Vishay (`stub`), Care.com and Japanese era labels, each quoting its source. The Care.com vector expects `RULE_CONFLICT` with the affected years under the inclusive reading of its year rule ([ADR-0033](ADR-0033-anchored-subdivision-and-rule-conflict)); the era vector covers 令和8年度 and both labels of the 2019 fiscal year ([ADR-0037](ADR-0037-eras-and-templates-ambiguous)). Costco and Kroger, listed here until 21 Nov 2026, have had cited vectors since 0.2.0 that use no 0.3 feature, so item 3 covers them ([ADR-0035](ADR-0035-extra-week-standalone-and-by-year)).
2. The definition parser and label parser have been fuzzed for at least 24 CPU hours in total with no panic, hang or unbounded allocation.
3. All earlier gate checks still pass.

## The quality track

From 0.4, each release adds checks that its gate and every later gate keep ([ADR-0039](ADR-0039-interoperability-release-and-quality-track)):

| Release | Checks added |
| --- | --- |
| 0.4 | cargo-semver-checks against the last release; cargo-deny; OpenSSF Scorecard; a benchmark job; an npm size budget; written MSRV, deprecation and 0.x stability policies |
| 0.6 | A comparison page with other tools, each claim reproduced by a script that the docs workflow runs |
| 0.7 | A fuzz run of at least 24 CPU hours over each release's parsers |
| 1.0 | The SLSA build level and the reproducibility of release builds, stated with evidence |

cargo-mutants and Kani run weekly or on release candidates from 0.4. They are not gate items: surviving mutants and failed proofs are filed as issues.

**Added by [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track)** (accepted on 11 Dec 2026). The track also adds the checks below, and cargo-mutants is a gate item from 0.5. The [Testing-Strategy](Testing-Strategy) page gives each method's status and plan.

| Release | Checks proposed |
| --- | --- |
| 0.4 | Coverage of `crates/core` with a floor set from the 0.4 baseline; a weekly deep property profile; regression files for every property test; a `Send` and `Sync` assertion; a free-threaded concurrency test; a `TZ` and `LANG` transcript test; the previous release's vectors in CI; fuzz targets for `parent`, `dimension`, range operations and the CLI's arguments; metamorphic tests; the cargo-mutants baseline, triaged. The 0.7 fuzz run moves to 0.4. |
| 0.5 | Mutation gate for `date.rs`, `timeline.rs`, `calendar.rs`, `definition.rs` and `label.rs`; Hypothesis and fast-check properties; Kani proofs for `date.rs`; fuzz targets for the MCP tools, `describe` and `infer`; a kept fuzz corpus |
| 0.6 | Soak tests of the bindings with memory thresholds; benchmark regression thresholds |
| 0.7 | Properties and fuzz targets for the 0.7 operations and bulk paths |
| 0.8 | Mutation gate for every module of `crates/core` |

## The bindings track

From 0.4, releases add one conformance stream, and from 0.5 languages through one C ABI ([ADR-0041](ADR-0041-cross-language-contract)):

| Release | Added |
| --- | --- |
| 0.4 | The conformance stream `conformance/cases.jsonl` with one checker |
| 0.5 | The C ABI (`fiscalclock.h`, ABI version 1) and the C and C++ package on GitHub Releases; Go (from a separate fiscalclock-go repository) and .NET (NuGet) |
| 0.6 | Java and Kotlin (Maven Central) and Ruby (RubyGems) |
| 0.7 | PHP (Packagist) |
| 1.0 | The C ABI and the JSON contract frozen at version 1 |

Every package wraps the C ABI, carries the core's version number and passes the full conformance stream on Linux (x86_64 and arm64), macOS (arm64) and Windows (x86_64). R, Swift, Elixir and Dart follow in 1.x releases.

## Phase 4: v0.4

Theme: the calendar table everywhere ([ADR-0039](ADR-0039-interoperability-release-and-quality-track)).

Scope:

- [ADR-0042](ADR-0042-dimension-columns-for-0-4) defines `week_of_quarter`, `week_of_period`, `period_of_quarter`, the running numbers `year_seq`, `quarter_seq`, `period_seq` and `week_seq`, and the lengths `days_in_year`, `days_in_quarter`, `days_in_period` and `weeks_in_year` ([#175](https://github.com/Karthik-beta/fiscalclock/issues/175)).
- [ADR-0043](ADR-0043-range-operations) defines the range operations for periods overlapping a range, period-to-date ranges and trailing N periods ([#176](https://github.com/Karthik-beta/fiscalclock/issues/176)).
- The JSON Schema for definitions generated from the Rust types ([ADR-0009](ADR-0009-json-schema-from-rust-types); [#177](https://github.com/Karthik-beta/fiscalclock/issues/177)).
- [ADR-0044](ADR-0044-command-line-interface-and-export-formats) defines the CLI and its CSV, Parquet and SQL `INSERT` exports for the date dimension ([#178](https://github.com/Karthik-beta/fiscalclock/issues/178)).
- The 0.4 quality-track checks ([#179](https://github.com/Karthik-beta/fiscalclock/issues/179); the ADR-0040 items are [#180](https://github.com/Karthik-beta/fiscalclock/issues/180)).

The maintainer accepted the Phase 4 decisions in [#174](https://github.com/Karthik-beta/fiscalclock/issues/174). [#181](https://github.com/Karthik-beta/fiscalclock/issues/181) tracks the Gate E close-out, release candidate and upgrade guide.

**Gate E**:

1. Oracle vectors pass for every new dimension column and range operation in Rust, Python and JavaScript.
2. Every conformance vector's definition validates against the generated JSON Schema.
3. The CLI's CSV export equals `dimension` byte for byte for the NRF, Apple and Vishay vectors.
4. The 0.4 quality-track checks run in CI.
5. `conformance/cases.jsonl` is generated from the conformance vectors and checked in CI, and the Rust, Python and JavaScript suites replay it with identical bytes. Added by [ADR-0041](ADR-0041-cross-language-contract) (amended: the C ABI item moves to Gate F).
6. All earlier gate checks still pass.

Added by [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track):

- The `coverage` job fails below a floor set from the 0.4.0 release candidate's measured line and region coverage of `crates/core/src`.
- The weekly `deep-properties` run, at 100 times the pull-request case counts, passed before the tag.
- The cargo-mutants baseline over `crates/core` is published and every missed mutant is killed by a test or listed as equivalent with a reason.
- The free-threaded concurrency test passes on CPython 3.14t, and the `TZ` and `LANG` transcripts equal the default ones.
- The previous release's vectors pass against the new core, except cases the changelog lists with their issue.
- Each fuzz target has run for at least 8 CPU hours on the release candidate, 24 in total, with nothing found and no reproducible crash issue open.
- No issue labelled `type: bug` and `priority: p0` is open.

### Gate E release evidence

The [0.4.0 release](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.4.0) came from `ddf7ce0`. The corresponding [CI](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610797) and [docs](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610824) runs passed.

1. The Rust, Python and JavaScript conformance jobs passed the dimension and range oracle vectors in the stable CI run.
2. The [docs verification job](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610824/job/155724274006) checked the definitions against the generated schema.
3. The [CLI job](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610797/job/155724309964) verified the three byte-for-byte CSV comparisons.
4. The stable run passed [coverage](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610797/job/155724309960) and [CPython 3.14t](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610797/job/155724310032). [#205](https://github.com/Karthik-beta/fiscalclock/pull/205) records the coverage floors and remaining quality checks. On [RC3](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.4.0-rc.3), [deep properties](https://github.com/Karthik-beta/fiscalclock/actions/runs/50448170627) passed, [fuzzing](https://github.com/Karthik-beta/fiscalclock/actions/runs/50447413622) recorded 41.81 CPU hours across five targets with zero crashes, timeouts or out-of-memory findings, and [mutation testing](https://github.com/Karthik-beta/fiscalclock/actions/runs/50447427280) reported zero missed mutants.
5. The [identical-output job](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610797/job/155725011314) compared the Rust, Python and JavaScript transcripts byte for byte.
6. The stable [aggregate CI check](https://github.com/Karthik-beta/fiscalclock/actions/runs/50468610797/job/155726422263) and docs run passed the earlier checks.

The maintainer approved an exception to the seven-day RC3 waiting period for this release in [#207](https://github.com/Karthik-beta/fiscalclock/pull/207). Hosted jobs separately verified the [RC3](https://github.com/Karthik-beta/fiscalclock/actions/runs/50460695282) and [stable](https://github.com/Karthik-beta/fiscalclock/actions/runs/50470634520) registry files and provenance. The website moved to the stable packages in [#208](https://github.com/Karthik-beta/fiscalclock/pull/208).

## Phase 5: v0.5

Theme: agents and discovery. This was most of Phase 6 until [ADR-0039](ADR-0039-interoperability-release-and-quality-track).

Scope:

- The MCP server, shipped through the npm and PyPI packages ([ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)) and listed in the [MCP registry](https://modelcontextprotocol.io/registry/quickstart); the CLI's remaining commands.
- `describe` and `infer`.
- The JSON Schema published at a versioned URL.
- The C ABI and its C package ([ADR-0041](ADR-0041-cross-language-contract)).
- A usage guide written for coding agents; its form needs an ADR.
- The `fiscalyear` compatibility module.

`llms.txt` and Markdown copies of the documentation, planned for 0.6 until ADR-0039, are already built by the website.

**Gate F**:

1. The MCP server passes the conformance checks of the MCP specification revision current at release that apply to a stdio server that offers only tools, and every tool's output validates against its output schema. [ADR-0048](ADR-0048-mcp-server) lists the scenarios that run and the eight checks that do not apply.
2. `infer` returns the correct definition first, or tied for first with every definition the dates cannot tell apart, for every cited definition in `conformance/vectors/cited/` whose shape it covers, given its reported period end dates. Each cited definition outside that shape is listed with the reason. Changed by [ADR-0046](ADR-0046-scope-of-0-5).
3. Every conformance vector's definition validates against the published JSON Schema.
4. Moved to Gate G by [ADR-0046](ADR-0046-scope-of-0-5).
5. The `fiscalyear` module reproduces the examples in `fiscalyear` 0.4.0's documentation, with each difference listed and explained.
6. The C ABI passes the full conformance stream byte for byte from C, and its header is generated and checked in CI. Added by [ADR-0041](ADR-0041-cross-language-contract); its Go and .NET part moved to Gate G by [ADR-0046](ADR-0046-scope-of-0-5).
7. All earlier gate checks still pass.

Added by [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track): cargo-mutants exits with 0 on `date.rs`, `timeline.rs`, `calendar.rs`, `definition.rs` and `label.rs` on the release candidate; the Hypothesis and fast-check properties pass; the Kani harnesses for `date.rs` pass; the MCP, `describe` and `infer` fuzz targets meet the per-target fuzz item.

## Phase 6: v0.6

Theme: where people already work.

Scope:

- A dbt package that ships a fiscal date table generated by fiscalclock and macros to join it, listed on the dbt Hub, with a guide to a 4-4-5 calendar with a 53rd week.
- Tested recipes for Snowflake Python UDFs, Databricks and Fabric notebooks, and Power BI's Python step, using the existing wheel.
- A conda-forge feedstock and prebuilt CLI binaries.
- The pandas accessor.
- The definition registry in a separate repository ([ADR-0027](ADR-0027-registry-location-and-reviewers)), seeded from the cited definitions in `conformance/`, and the Go and .NET packages (both moved from 0.5 by [ADR-0046](ADR-0046-scope-of-0-5)).
- The registry opened to contributors: an issue form, a validation action, one test file per entry, and a guide for contributors.
- Guides: choosing where the 53rd week goes, parsing labels such as "FY26 Q3", date tables for DuckDB, Postgres and Snowflake, and moving from a DAX pattern, dbt-date or fiscal-calendar.
- The comparison page (quality track).

**Gate G**:

1. The dbt package installs with `dbt deps` from its tag. On the DuckDB adapter in CI, its table equals `dimension` for the NRF, Apple and Vishay vectors.
2. The add-a-calendar form and validation action have taken one entry from an issue to a merged registry entry.
3. Every guide's code runs in the website's example tests, and its output matches a cited vector.
4. Every claim on the comparison page is reproduced by a script that the docs workflow runs.
5. The Go, .NET, Java, Kotlin and Ruby packages pass the full conformance stream byte for byte on Linux, macOS and Windows. Added by [ADR-0041](ADR-0041-cross-language-contract); Go and .NET moved from Gate F by [ADR-0046](ADR-0046-scope-of-0-5).
6. Every registry entry has a cited source and passes its own vectors, and `infer` ranks its definition as Gate F item 2 requires. Moved from Gate F by [ADR-0046](ADR-0046-scope-of-0-5).
7. All earlier gate checks still pass.

Added by [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track): the soak tests show no growth in WebAssembly linear memory or Python reference counts between 10,000 and 1,000,000 calls after warm-up; the benchmark job fails on a regression larger than the threshold set from the spread measured in 0.4 and 0.5.

## Phase 7: v0.7

Theme: comparisons and amounts. This joins the old Phase 5 and the proration and bulk paths of the old Phase 4.

Scope:

- `comparable` (fiscal, truncated and restated modes with a stated target year), `equivalent_day` (`same_position` and `same_weekday`, no default; `same_date` for fixed-date years) and cross-calendar `map`.
- Prior-period dimension columns and a required end-of-period rule for shifts.
- Proration: `split` with a required basis and `allocate` by largest remainder. Which 30/360 variants the basis names is decided by an amendment to [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration).
- Bulk paths: the Arrow PyCapsule Interface in Python and typed arrays in JavaScript; optional `chrono`, `jiff` and `time` conversions in Rust.

**Gate H**:

1. Proration properties pass in every binding: shares sum to exactly 1, allocated amounts sum to the input.
2. Every 30/360 variant offered reproduces a cited worked example.
3. Restated-view vectors reproduce NRF's published restatement for every 53-week year from 2009 to 2028 that NRF documents.
4. Equivalent-day vectors cover both modes, including `NO_COUNTERPART` for week 53 under `same_position`.
5. Mapping vectors cover calendars with different year types and confirm that overlap days sum to the period's length.
6. A fuzz run of at least 24 CPU hours over the release's parsers finds no panic, hang or unbounded allocation.
7. The PHP package passes the full conformance stream byte for byte on Linux, macOS and Windows. Added by [ADR-0041](ADR-0041-cross-language-contract).
8. All earlier gate checks still pass.

Added by [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track): item 6 moves to Gate E and apply per target; the properties of `split`, `allocate`, `map`, `comparable` and `equivalent_day` pass in Rust, Python and JavaScript; their fuzz targets and the bulk-path targets meet the per-target fuzz item.

## Phase 8: v0.8

Theme: the 1.0 API review. After 0.8.0 the definition format and API change only to fix a defect.

Scope: every public item in every package listed with a decision (keep, rename or remove); every deprecated item removed; at least one `1.0.0-rc` published to crates.io, PyPI and npm.

**Gate I**:

1. The API review is published, and cargo-semver-checks and the bindings' type checks pass against it.
2. A `1.0.0-rc` has been published to every registry the project uses, those of the bindings track included, with a fixed period for feedback. Added by [ADR-0041](ADR-0041-cross-language-contract).
3. Every language passes the full conformance stream byte for byte. Added by [ADR-0041](ADR-0041-cross-language-contract).
4. All earlier gate checks still pass.

Added by [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track): cargo-mutants exits with 0 on every module of `crates/core` on the release candidate, and every ADR-0040 check passed on the `1.0.0-rc` commit.

## Phase 9: v1.0

Scope: freeze spec version 1 and API version 1; run a second implementation (ThreeTen-Extra's AccountingChronology) as a differential test in CI; complete the user documentation and cookbook; security review of the parsers; a written support policy. The C ABI and spec version 1 are frozen with the definition format. This was Phase 7 until [ADR-0039](ADR-0039-interoperability-release-and-quality-track).

There is no gate after Phase 9; 1.0.0 is published when every earlier gate check passes and the maintainers agree, through an ADR, that the format can be frozen.

## After 1.0

These additions need no change to the definition format, so they ship in 1.x releases, each with its own ADR and gate: `check` of a dataset's periods against a calendar, alignment to calendar quarters, consolidation lag, `diff` between definitions, BI exports that must load into their tool, ERP imports, a DuckDB extension, a Polars plug-in, more wheel platforms and support for Deno and Bun, and the conformance vectors as a standalone suite. [Roadmap to 1.0: proposal](Roadmap-to-1.0-Proposal) holds their research and draft gates.

<!-- cspell:ignore SLSA Kani Postgres proptest Packagist Kotlin -->
