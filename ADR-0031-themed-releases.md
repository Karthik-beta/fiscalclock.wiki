# ADR-0031: Split Phase 2 into themed releases; 0.2.0 is calendars that change

The old Phase 2 is split into three releases with one theme each: 0.2.0 lets a calendar change its year rule on a date, 0.3.0 adds irregular shapes, and 0.4.0 adds range operations and amounts; the later phases move back by two numbers.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 15 Nov 2026 by the maintainer, in the session that planned 0.2.0; the pull request that implements it will be linked here. It changes the [Roadmap](Roadmap)'s phases and gates, which needs an ADR ([ADR-0001](ADR-0001-record-architecture-decisions)). The format for 0.2.0 is decided separately in [ADR-0032](ADR-0032-year-rule-history-and-transitions). As of 15 Nov 2026 the GitHub [milestones](https://github.com/Karthik-beta/fiscalclock/milestones) still carry the old phase titles and descriptions; the maintainer will rename them.

Implemented in: [pull request 79](https://github.com/Karthik-beta/fiscalclock/pull/79).

Amended by [ADR-0039](ADR-0039-interoperability-release-and-quality-track) (Accepted 8 Dec 2026), which reorders the releases from 0.4 onwards. The phase table below is kept as decided on 15 Nov 2026; the [Roadmap](Roadmap) has the current one.

## Context

Until this decision, the Roadmap's Phase 2 (last reviewed 1 Nov 2026) put every feature reserved in 0.1.0, and several unrelated ones, into the single release 0.2.0:

- `exceptions` (`overrides`, `history`, `transitions`) and `table` years ([ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0022](ADR-0022-table-years-with-period-boundaries));
- the `anchored` subdivision, `stub` ([ADR-0024](ADR-0024-stub-semantics)), special periods, `extra_week.standalone` and `by_year`, `first_full` week numbering and eras;
- the validation codes `TEMPLATES_AMBIGUOUS` and `RULE_CONFLICT`;
- range operations and proration (`split`, `allocate`);
- bulk paths (the Arrow PyCapsule Interface, JavaScript typed arrays, optional `chrono`, `jiff` and `time` conversions);
- per-binding benchmarks;
- the JSON Schema generated from the Rust types ([ADR-0009](ADR-0009-json-schema-from-rust-types));
- and, in Gate C, fuzzing for 24 CPU hours.

These are about ten separate pieces of work. They change different parts of the project (the definition format, the operations, the bindings' bulk paths, the benchmarks, the schema and the test infrastructure), and a user who needs one of them, such as a transition period, can use it without the others. 0.2.0 therefore had no single purpose a user could name, and it could not ship until the last of them was done, so a finished feature waited on unrelated ones.

For one theme, a change of year rule through a transition period, the repository already holds quoted company records that spec version 1 cannot express. [`research/filers/`](https://github.com/Karthik-beta/fiscalclock/tree/main/research/filers) quotes the annual reports of four Indian companies that changed their financial year end and reported one transition period of a length other than twelve months. Three of them are the subject of Gate C:

| Company | Transition period | Source |
| --- | --- | --- |
| Procter & Gamble Hygiene and Health Care | Nine months, 1 July 2024 to 31 March 2025, between July to June and April to March years | [`pg-hygiene.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/pg-hygiene.md) |
| Siemens Limited | Eighteen months, 1 October 2024 to 31 March 2026, "FY 2024-26", between October to September and April to March years | [`siemens-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/siemens-india.md) |
| Linde India | Fifteen months, 1 January 2022 to 31 March 2023, between calendar years and April to March years | [`linde-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/linde-india.md) |

Each research note states that spec version 1 can express the years on either side of the change as two separate definitions, but not the change itself.

The fourth is Thomas Cook (India): fifteen months from 1 January 2014 to 31 March 2015, between calendar years and April to March years ([`thomas-cook-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/thomas-cook-india.md)). It is not in Gate C. Its record was last reviewed on 3 Nov 2026, before ADR-0032 was accepted, and gives no 0.2.0 definition or cited vector ([`research/filers/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/README.md)); its change has the same shape as Linde India's, calendar years to April to March years through fifteen months, so it would add no case that the Linde India vector does not already cover.

The project follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) ([GOVERNANCE.md](https://github.com/Karthik-beta/fiscalclock/blob/main/GOVERNANCE.md)). For versions from 1.0.0 it says the minor version "MUST be incremented if new, backward compatible functionality is introduced to the public API", and the patch version is for "backward compatible bug fixes" (items 7 and 6). For 0.y.z it says "Anything MAY change at any time" (item 4). Cargo treats versions as compatible when "their left-most non-zero major/minor/patch component is the same", so `0.2.3` matches `>=0.2.3, <0.3.0` ([Cargo reference](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)).

## Decision drivers

- Each release has one purpose that a user can name and test.
- A finished theme ships without waiting for unrelated work.
- Gates stay evidence-based: every theme closes with cited vectors or properties, not a feature count.
- Version numbers keep the meaning the project will need from 1.0.0: features in minor releases, fixes in patch releases.
- Nothing reserved in 0.1.0 is dropped; each reserved feature keeps a planned release.

## Considered options

### Option 1: Keep the bundled Phase 2

Pros:

- No change to the Roadmap, the milestones or the planned releases named across the wiki and in each `UNSUPPORTED_FEATURE` hint.
- One release to announce and one gate to run.

Cons:

- 0.2.0 waits for the slowest of about ten features, including 24 CPU hours of fuzzing.
- Users who need only one feature, such as a transition period, wait for all of them.
- One gate mixes unrelated checks, so a failing proration property blocks a calendar feature.

### Option 2: Split Phase 2 by theme into 0.2, 0.3 and 0.4 (chosen)

Pros:

- Each release has a theme: calendars that change, irregular shapes, ranges and amounts.
- Each gate checks only its theme, plus every earlier gate.
- The theme for which the repository already has quoted filings and a definition for each, the three Indian transition periods, ships first.
- Features land in minor releases, which matches what Semantic Versioning requires from 1.0.0.

Cons:

- Two more releases before 1.0.0, each with its own release run and announcement.
- Every page and hint that names a planned release must be updated, and the GitHub milestones renamed.
- `exceptions.overrides`, table years and the other features of 0.3.0 and 0.4.0 arrive after 0.2.0 has shipped. Under Option 1 they would all have arrived in 0.2.0, so if that single release had shipped when planned, they would have arrived sooner than they will under this option.

### Option 3: Ship features one per patch release (0.2.1, 0.2.2, and so on)

Pros:

- Each feature ships as soon as it is ready.
- No release waits for another theme.

Cons:

- Patch releases would carry new functionality, which Semantic Versioning reserves for minor releases from 1.0.0 (item 7). For 0.y.z the specification allows anything (item 4), and Cargo treats a 0.2.z patch as compatible, so this is not forbidden today, but it would teach users that a patch update can add format features, a meaning the project would have to undo at 1.0.0.
- Gates would have to be cut per feature, or skipped for patch releases.
- Rejected for the first reason.

## Decision

Option 2. The phases after Phase 1 become:

| Phase | Release | Theme | Scope | Closing gate |
| --- | --- | --- | --- | --- |
| Phase 2: v0.2 | 0.2.0 | Calendars that change | `exceptions.history` with optional transition periods, the label placeholder `{yy_end}`, and year numbers that may skip only at a change ([ADR-0032](ADR-0032-year-rule-history-and-transitions)) | Gate C |
| Phase 3: v0.3 | 0.3.0 | Irregular shapes | `table` years and the `table` subdivision ([ADR-0022](ADR-0022-table-years-with-period-boundaries)), with `year_number: "table"` becoming `INVALID_VALUE` as ADR-0022 decides; `stub` ([ADR-0024](ADR-0024-stub-semantics)); `anchored`; special periods; `extra_week.standalone` and `by_year`; `first_full`; eras; `exceptions.overrides`; `RULE_CONFLICT` and `TEMPLATES_AMBIGUOUS` | Gate D |
| Phase 4: v0.4 | 0.4.0 | Ranges and amounts | Range operations; proration (`split`, `allocate`); bulk paths (Arrow PyCapsule Interface, typed arrays, `chrono`, `jiff` and `time` conversions); benchmarks; the JSON Schema from the Rust types ([ADR-0009](ADR-0009-json-schema-from-rust-types)) | Gate E |
| Phase 5: v0.5 | 0.5.0 | Comparable periods | The old Phase 3: `comparable`, `equivalent_day`, cross-calendar `map` | Gate F |
| Phase 6: v0.6 | 0.6.0 | Agent tooling | The old Phase 4: CLI, MCP server, `describe`, `infer`, the schema at a versioned URL, the registry, the `fiscalyear` compatibility module, the pandas accessor | Gate G |
| Phase 7: v1.0 | 1.0.0 | Stability | The old Phase 5 | none |

Gates are lettered in phase order. Their content:

- **Gate C (0.2):** cited vectors for the transition periods of P&G Hygiene and Health Care, Siemens Limited and Linde India; an independent generator for calendars with history and transitions; the differential test against the day-walking reference implementation for definitions with history entries; property tests for definitions with exceptions; every 0.1.0 vector passing unchanged with no `calendar_id` change for definitions without exceptions; and all Gate B checks. The full list is on the [Roadmap](Roadmap#phase-2-v02).
- **Gate D (0.3):** the old Gate C items for Vishay, Costco, Kroger and Care.com (Care.com expecting `RULE_CONFLICT`), and the fuzzing check.
- **Gate E (0.4):** the old Gate C proration properties.
- **Gate F (0.5):** the old Gate D, unchanged.
- **Gate G (0.6):** the old Gate E, unchanged.

Every gate also requires all earlier gate checks to pass.

The reserved features keep their 0.1.0 behaviour until their release: each is rejected with `UNSUPPORTED_FEATURE`, and only the planned release named in the hint changes. Hint wording is not part of the API.

## Consequences

Good:

- 0.2.0 has one purpose, backed by three cited filings, and can ship when its own gate passes.
- Each later gate is smaller and checks one theme.
- No reserved feature is dropped.

Bad:

- 1.0.0 is two minor releases further away in number, though not necessarily in time.
- Every wiki page, spec hint and README sentence that names a planned release must be updated. The README sentence "A command-line interface and an MCP server are planned for 0.4.0." and the `UNSUPPORTED_FEATURE` hints are in the repository, not the wiki, and need their own change.
- The GitHub milestones must be renamed and two added, which only the maintainer can do.

## Links

- [Roadmap](Roadmap), [PDR](PDR), [ADR-Index](ADR-Index)
- [ADR-0032](ADR-0032-year-rule-history-and-transitions) (the 0.2.0 format)
- [`research/filers/`](https://github.com/Karthik-beta/fiscalclock/tree/main/research/filers)
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html), [Cargo: specifying dependencies](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)
- The Design decisions category of Discussions does not exist yet, and no tracking issue is linked yet ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).
- Related: [ADR-0009](ADR-0009-json-schema-from-rust-types), [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0024](ADR-0024-stub-semantics)
