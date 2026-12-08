# ADR-0039: Add releases 0.7 to 0.9 and a quality track before 1.0

Three releases are added between 0.6.0 and 1.0.0, each with one theme:

- **0.7.0** takes calendars to the BI tools, ERPs, dataframes and runtimes where they are used.
- **0.8.0** puts fiscalclock inside the tools where people already build fiscal calendars by hand, and opens the registry to contributors.
- **0.9.0** adds the finance workflows that follow "which period is this?", and is the last release in which the format and API may change.

0.6.0 stays about agent tooling, and 1.0.0 only freezes what 0.9.0 settled. From 0.4.0, each release also adds quality checks that every later gate keeps. The 1.0 phase is renumbered from Phase 7 to Phase 10.

Last reviewed: 8 Dec 2026

## Status

**Proposed** on 8 Dec 2026. It would change the [Roadmap](Roadmap)'s phases and gates, which needs an ADR ([ADR-0001](ADR-0001-record-architecture-decisions)). It amends [ADR-0031](ADR-0031-themed-releases) and does not replace it: the themes and gates for 0.4, 0.5 and 0.6 that ADR-0031 set stay as they are, except where the Decision below says otherwise.

The full proposal, with the research behind it, is [Roadmap to 1.0: proposal](Roadmap-to-1.0-Proposal). Separate ADRs, listed under [Consequences](#consequences), must decide its feature-level changes. This ADR decides only the phases, the quality track and the gates.

Discussion: the Design decisions category of Discussions does not exist yet, and no issue is linked yet ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).

## Context

The [Roadmap](Roadmap) as of 6 Dec 2026 has four phases left:

- 0.4, ranges and amounts;
- 0.5, comparisons;
- 0.6, agent tooling;
- 1.0, stability.

Phase 6 bundles two kinds of work. Its agent tooling is the CLI, the MCP server, `describe`, `infer`, the published schema and the registry. Its ecosystem modules are the `fiscalyear` compatibility module and the pandas accessor.

The research on 8 Dec 2026 ([proposal](Roadmap-to-1.0-Proposal#what-the-research-found)) found five things that the current phases do not plan for.

1. **BI tools read a calendar table they cannot build.**
   - Power BI's calendar-based time intelligence reads a calendar from metadata on a table whose columns are mapped to categories, and its week functions work only with such a calendar. The feature is labelled "(preview)" as of 8 Dec 2026 ([Learn](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence)).
   - Looker custom calendars read a calendar table and need `prev_week_num` and `prev_day_num` columns for period-over-period comparison when a year is not 52 weeks ([Looker docs](https://docs.cloud.google.com/looker/docs/2616/custom-calendars?hl=en)).
   - dbt MetricFlow maps custom granularities to columns of a time spine that the user computes ([dbt docs](https://docs.getdbt.com/docs/build/metricflow-time-spine)).
   - fiscalclock's `dimension` already builds such a table, but no phase plans to export it in these tools' shapes.
2. **ERPs hold calendars as period tables.** SAP allows up to four special periods and year-dependent period ends ([SAP Learning](https://learning.sap.com/courses/maintaining-financial-accounting-core-settings/managing-fiscal-year-variants)). Table years ([ADR-0022](ADR-0022-table-years-with-period-boundaries)) and special periods ([ADR-0034](ADR-0034-special-periods)) can represent these tables, but no phase plans to import them.
3. **The repository lacks checks that well-regarded libraries use.**
   - fiscalclock already has cited conformance vectors, byte-identical output across languages, a day-walking reference, property tests and 24 CPU hours of fuzzing.
   - As of 8 Dec 2026, none of `.github/workflows/` runs these: an API-compatibility check ([cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks)), a dependency policy ([cargo-deny](https://github.com/EmbarkStudios/cargo-deny)), mutation testing ([cargo-mutants](https://mutants.rs/)), [OpenSSF Scorecard](https://github.com/ossf/scorecard), benchmarks, or a package size budget.
   - The Roadmap places benchmarks in 0.4 and the parser security review in 1.0. It plans none of the others.

4. **Adoption comes mostly from being part of other tools, and from contributed data.**
   - The most downloaded libraries in this space are dependencies of bigger tools:
     - python-dateutil of pandas;
     - pendulum of Apache Airflow;
     - holidays of Prophet and Home Assistant ([proposal](Roadmap-to-1.0-Proposal#what-makes-libraries-like-this-widely-used)).
   - holidays grows its data through contributors under a cited-source rule.
   - People who need fiscal calendars today copy hand-written SQL or DAX, or use dbt-date, which says it "is no longer actively supported" ([dbt-date](https://github.com/calogica/dbt-date)).
   - No phase plans a dbt package, a DuckDB extension, warehouse recipes or contributor tooling for the registry.
5. **Finance teams ask further questions that fit the scope.**
   - They need to check reported periods against a calendar: XBRL US's [DQC_0006](https://xbrl.us/dqc_0006) checks them against day-count bands.
   - They need to align fiscal periods to calendar quarters, as the SEC's frames API does ([SEC](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)).
   - They need to consolidate entities whose year ends differ by up to three months ([IFRS 10](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs10.html), paragraph B92).
   - No phase plans any of these, and the format is to be frozen at 1.0 before they are tried.

Two design rules constrain the answer. Design rule 1 ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)) forbids any public function, constructor, constant, enum variant or module named after an organisation, country, standard or calendar family. Adding a dependency to `crates/core` needs the maintainer's agreement.

## Decision drivers

- Each release keeps one purpose that a user can name and test (ADR-0031's first driver).
- The calendar table that fiscalclock already builds reaches the tools that consume it.
- Quality checks start early and keep running, rather than being added all at once before 1.0.
- `crates/core` keeps its dependencies and its design rules.
- 1.0.0 freezes a format that has been used through real exports and imports.

## Considered options

### Option 1: Keep the current phases

Pros:

- No change to the Roadmap, the milestones or the wiki pages that name releases.
- 1.0.0 stays one minor release closer in number.

Cons:

- No release plans BI exports or ERP imports.
- Quality checks other than benchmarks, fuzzing and the security review stay unplanned.
- 0.6.0 mixes agent tooling with ecosystem modules.

### Option 2: Put the interoperability work into 0.6

Pros:

- No new release number.
- The CLI that would carry the exports ships in the same release.

Cons:

- 0.6.0 gains a second theme, which is the problem ADR-0031 solved for the old Phase 2.
- 0.6.0 cannot ship until every export and import passes its gate, so agent tooling would wait on unrelated work.

### Option 3: Ship interoperability after 1.0, in separate packages

Pros:

- 1.0.0 comes sooner.
- Exports can be versioned on their own.

Cons:

- The format would be frozen before it is tried against real ERP period tables and BI calendar metadata. A gap found later could then be fixed only through spec version 2.
- Users of BI tools, the largest group the research found asking for calendar tables, wait until after 1.0.

### Option 4: Releases 0.7 to 0.9, and a quality track from 0.4 (proposed)

Pros:

- Each release keeps one theme: 0.6 agent tooling, 0.7 interoperability, 0.8 adoption, 0.9 finance workflows, 1.0 stability.
- The last format changes (0.9) come after the format has met real users through 0.7 and 0.8.
- The format meets real ERP tables and BI metadata before it is frozen.
- Each quality check, once added, runs on every later release, so each problem is found in the release that introduces it.

Cons:

- 1.0.0 is three more minor releases away in number.
- Every page that names Phase 7 or the release after 0.6 must be updated, and three milestones added, which only the maintainer can do.
- Some 0.8 items depend on others: dbt Hub listing, DuckDB's Rust template and any upstream pull request. The gate therefore checks only what the project controls.
- Each quality check adds CI time. cargo-mutants and Kani are slow, so they run weekly or on release candidates, not on every pull request.

## Decision

Option 4. The phases after Phase 3 become:

| Phase | Release | Theme | Closing gate |
| --- | --- | --- | --- |
| Phase 4: v0.4 | 0.4.0 | Ranges and amounts, as ADR-0031 decides | Gate E |
| Phase 5: v0.5 | 0.5.0 | Comparisons, as ADR-0031 decides | Gate F |
| Phase 6: v0.6 | 0.6.0 | Agent tooling: CLI, MCP server, `describe`, `infer`, the schema at a versioned URL, `llms.txt`, the registry | Gate G |
| Phase 7: v0.7 | 0.7.0 | Interoperability and reach: BI exports, ERP imports, the `fiscalyear` compatibility module and the pandas accessor (moved from 0.6), wider wheel and runtime support, the conformance vectors as a standalone suite | Gate H |
| Phase 8: v0.8 | 0.8.0 | Where people already work: a dbt package, a DuckDB extension, warehouse and notebook recipes, more ways to install, the registry opened to contributors, importers, guides | Gate I |
| Phase 9: v0.9 | 0.9.0 | Finance workflows (`check` of a dataset's periods, alignment to calendar quarters, consolidation lag, `diff` between definitions) and the 1.0 API review; after 0.9.0 the format and API change only to fix a defect | Gate J |
| Phase 10: v1.0 | 1.0.0 | Stability, as ADR-0031 decides for the old Phase 7, plus at least one release candidate and a written support policy | none |

Exports and imports are input and output formats of the CLI or a separate package. They are not operations of `crates/core`, and they add no core dependency.

**The quality track.** Each check below is added in the release shown and becomes a gate item for that release and every later one:

| Release | Checks added |
| --- | --- |
| 0.4 | cargo-semver-checks against the last release; cargo-deny; OpenSSF Scorecard; a benchmark job; an npm size budget; written MSRV, deprecation and 0.x stability policies; a first cargo-mutants run, with every surviving mutant in `crates/core` either killed by a test or recorded as equivalent with a reason |
| 0.5 | Kani proofs that `Date` arithmetic and the year-boundary functions cannot overflow or panic for any date in the supported range; a fuzz run of at least 24 CPU hours over each release's parsers |
| 0.6 | A comparison page with other tools, each claim reproduced by a script that the docs workflow runs |
| 0.7 | The conformance vectors published as a versioned suite |
| 1.0 | The SLSA build level and the reproducibility of release builds, stated with evidence |

**Gate H (0.7):**

1. Each BI export loads into its tool, and a week-to-date or period-over-period measure gives the values in a cited vector. The tool versions are recorded.
2. Each ERP import round-trips: importing a period table and listing the resulting periods gives the same dates.
3. The conformance suite passes on every wheel and runtime that is published.
4. All earlier gate checks still pass.

**Gate I (0.8):**

1. The dbt package installs with `dbt deps` from its tag. On the DuckDB adapter in CI, its table equals `dimension` for the NRF, Apple and Vishay vectors.
2. The DuckDB extension passes the standalone conformance suite through SQL on every platform it is built for.
3. The add-a-calendar form and validation action have taken one entry from an issue to a merged registry entry.
4. Every guide's code runs in the website's example tests, and its output matches a cited vector.
5. All earlier gate checks still pass.

**Gate J (0.9):**

1. `check` vectors cover exact matches, near misses with candidates, and ambiguous labels. The CLI checks a sample file with a cited expected report.
2. Alignment to calendar quarters reproduces the SEC frame of every fact in a cited sample from the SEC's companyfacts data, including a 52/53-week filer.
3. A consolidation vector reproduces a lag that a consolidated filing states, or the consolidation item is dropped from 0.9 if no such filing is found.
4. `diff` properties pass: a definition diffed with itself is empty, and a definition with history diffed with its first rule changes exactly from the first change date.
5. The 1.0 API review is published, and cargo-semver-checks and the bindings' type checks pass against it.
6. All earlier gate checks still pass.

Gates E, F and G gain only the quality-track items for their release. Their other items are unchanged.

## Consequences

Good:

- Each remaining release has one theme.
- The format is tested against real ERP and BI shapes, and in the tools where people already work, before it is frozen.
- People find fiscalclock where they look today, in dbt, DuckDB and their warehouse, rather than only on its own site.
- Problems that the new checks catch (API breaks, untested branches, unsafe dependencies, slowdowns) are found in the release that introduces them.

Bad:

- 1.0.0 is three minor releases further away in number.
- More pages and the milestones must change:
  - the Roadmap, the PDR's release columns (FR-086 moves to 0.7), the ADR index's Release column, and the [Agents-and-MCP](Agents-and-MCP) page where it names releases;
  - the GitHub milestones, where "Phase 7: v0.7", "Phase 8: v0.8" and "Phase 9: v0.9" milestones must be added and the 1.0 milestone renamed. Only the maintainer can do this.
- Weekly mutation and Kani runs use CI minutes.

Decisions this ADR leaves to separate ADRs:

- New `dimension` columns (sequence numbers, week of quarter and period, period lengths), for 0.4.
- Which 30/360 variants the proration basis names, as an amendment to [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration), for 0.4.
- Prior-period columns, and the end-of-period rule for shifts, for 0.5.
- The exports and imports, and how design rule 1 applies to format names such as TMDL, for 0.7.
- The dbt package and DuckDB extension: where they live, who maintains them, and how their versions follow the core's, for 0.8.
- `check`, alignment to calendar quarters, the consolidation lag and `diff`: their arguments, results and error codes, for 0.9.
- The 1.0 API review and the end of format changes after 0.9.0.
- A support and deprecation policy after 1.0.

## Links

- [Roadmap to 1.0: proposal](Roadmap-to-1.0-Proposal) (research and full scope)
- [Roadmap](Roadmap), [PDR](PDR), [Analysis](Analysis), [ADR-Index](ADR-Index)
- Amends [ADR-0031](ADR-0031-themed-releases)
- Related: [ADR-0004](ADR-0004-calendar-as-data-no-presets), [ADR-0009](ADR-0009-json-schema-from-rust-types), [ADR-0012](ADR-0012-arrow-pycapsule-bulk-path), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages), [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0027](ADR-0027-registry-location-and-reviewers), [ADR-0034](ADR-0034-special-periods)

<!-- cspell:ignore Kani TMDL SLSA Scorecard runtimes dataframes XBRL IFRS companyfacts -->
