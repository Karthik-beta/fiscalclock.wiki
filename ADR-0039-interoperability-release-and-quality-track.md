# ADR-0039: Add a 0.7 interoperability release and a quality track before 1.0

A new release, 0.7.0, takes calendars to the BI tools, ERPs, dataframes and runtimes where they are used, so that 0.6.0 stays about agent tooling and 1.0.0 stays about stability. From 0.4.0, each release also adds quality checks that every later gate keeps. The 1.0 phase is renumbered from Phase 7 to Phase 8.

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

The research on 8 Dec 2026 ([proposal](Roadmap-to-1.0-Proposal#what-the-research-found)) found three things that the current phases do not plan for.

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

### Option 4: A 0.7 interoperability release, and a quality track from 0.4 (proposed)

Pros:

- Each release keeps one theme: 0.6 agent tooling, 0.7 interoperability, 1.0 stability.
- The format meets real ERP tables and BI metadata before it is frozen.
- Each quality check, once added, runs on every later release, so each problem is found in the release that introduces it.

Cons:

- 1.0.0 is one more minor release away in number.
- Every page that names Phase 7 or the release after 0.6 must be updated, and a milestone added, which only the maintainer can do.
- Each quality check adds CI time. cargo-mutants and Kani are slow, so they run weekly or on release candidates, not on every pull request.

## Decision

Option 4. The phases after Phase 3 become:

| Phase | Release | Theme | Closing gate |
| --- | --- | --- | --- |
| Phase 4: v0.4 | 0.4.0 | Ranges and amounts, as ADR-0031 decides | Gate E |
| Phase 5: v0.5 | 0.5.0 | Comparisons, as ADR-0031 decides | Gate F |
| Phase 6: v0.6 | 0.6.0 | Agent tooling: CLI, MCP server, `describe`, `infer`, the schema at a versioned URL, `llms.txt`, the registry | Gate G |
| Phase 7: v0.7 | 0.7.0 | Interoperability and reach: BI exports, ERP imports, the `fiscalyear` compatibility module and the pandas accessor (moved from 0.6), wider wheel and runtime support, the conformance vectors as a standalone suite | Gate H |
| Phase 8: v1.0 | 1.0.0 | Stability, as ADR-0031 decides for the old Phase 7, plus at least one release candidate and a written support policy | none |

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

Gates E, F and G gain only the quality-track items for their release. Their other items are unchanged.

## Consequences

Good:

- Each remaining release has one theme.
- The format is tested against real ERP and BI shapes before it is frozen.
- Problems that the new checks catch (API breaks, untested branches, unsafe dependencies, slowdowns) are found in the release that introduces them.

Bad:

- 1.0.0 is one minor release further away in number.
- More pages and the milestones must change:
  - the Roadmap, the PDR's release columns (FR-086 moves to 0.7), the ADR index's Release column, and the [Agents-and-MCP](Agents-and-MCP) page where it names releases;
  - the GitHub milestones, where a "Phase 7: v0.7" milestone must be added and the 1.0 milestone renamed. Only the maintainer can do this.
- Weekly mutation and Kani runs use CI minutes.

Decisions this ADR leaves to separate ADRs:

- New `dimension` columns (sequence numbers, week of quarter and period, period lengths), for 0.4.
- Which 30/360 variants the proration basis names, as an amendment to [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration), for 0.4.
- Prior-period columns, and the end-of-period rule for shifts, for 0.5.
- The exports and imports, and how design rule 1 applies to format names such as TMDL, for 0.7.
- A support and deprecation policy after 1.0.

## Links

- [Roadmap to 1.0: proposal](Roadmap-to-1.0-Proposal) (research and full scope)
- [Roadmap](Roadmap), [PDR](PDR), [Analysis](Analysis), [ADR-Index](ADR-Index)
- Amends [ADR-0031](ADR-0031-themed-releases)
- Related: [ADR-0004](ADR-0004-calendar-as-data-no-presets), [ADR-0009](ADR-0009-json-schema-from-rust-types), [ADR-0012](ADR-0012-arrow-pycapsule-bulk-path), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages), [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0027](ADR-0027-registry-location-and-reviewers), [ADR-0034](ADR-0034-special-periods)

<!-- cspell:ignore Kani TMDL SLSA Scorecard runtimes dataframes -->
