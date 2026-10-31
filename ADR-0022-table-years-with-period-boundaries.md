# ADR-0022: Whether table years accept period boundaries

This open decision asks whether a `table` year may list the start date of each period as well as each year, which a full Nepali calendar would need.

Last reviewed: 31 Oct 2026

## Status

**Proposed** on 31 Oct 2026. Open in the research proposal ("Decisions to make before v0.1") and not decided by the maintainer. A thread in the Design decisions category of Discussions will be opened once the maintainer creates the Discussions categories. **Not built**: `table` years are reserved for 0.2 and rejected with `UNSUPPORTED_FEATURE` in 0.1.0 ([ADR-0021](ADR-0021-exceptions-and-table-years-release)).

## Context

A `table` year lists explicit start dates, one per year, for calendars whose year boundaries follow no Gregorian rule. The proposal's example is Nepal, whose year starts on Shrawan 1. The proposal says this falls on 16, 17 or 18 July, citing a user comment on the Akaunting forum; that source is a forum comment, so the fact is **unverified** ([Evidence](Evidence)). The example's dates are **illustrative**.

The proposal itself raises the question: Nepali months follow the Bikram Sambat calendar, which `calendar_months` cannot express, so a full Nepali calendar needs period boundaries in the table too. It concludes that the `table` type "should" accept optional period boundaries, but lists the question as undecided.

**Contradiction D2 (open).** The Nepal example uses `boundaries: [{start, number}]` and `year_number: "table"`, while the block table says `boundaries` is `[date, …]` and `year_number` is `start`, `end` or `majority`. This ADR decides the shape of `boundaries`, and with it whether a table entry can carry its own year number.

## Decision drivers

- Express real calendars whose months do not follow Gregorian months.
- Keep the blocks independent ([ADR-0005](ADR-0005-independent-definition-blocks)).
- Keep validation of tables simple: strictly increasing, no gaps, no overlaps.

## Considered options

### Option 1: Year boundaries only

Pros:

- Smallest change; `table` replaces only the year rule, and subdivision stays independent.

Cons:

- Cannot express Nepali months, so the Nepal example would only ever have Gregorian-month periods.

### Option 2: Optional period boundaries inside each table entry

Pros:

- Expresses Bikram Sambat months directly, as the proposal suggests.

Cons:

- Makes the `year` block carry subdivision data, which breaks the independence of blocks unless the spec states it as a dependency.
- Needs rules for what happens when both table periods and a `subdivision` block are present.

### Option 3: A separate `table` subdivision type

Pros:

- Keeps period boundaries in the `subdivision` block, where they belong under ADR-0005.
- Could also serve other listed calendars, such as ERP imports.

Cons:

- A table subdivision only makes sense with a table year (or must be keyed by date), which is a cross-block dependency of its own.

## Decision

None yet. This ADR is **Proposed**; it must be decided before `table` years are implemented in 0.2.

## Consequences

Whichever option is chosen:

- The shape of `boundaries` and the fate of `year_number: "table"` (D2) are settled together.
- New validation codes may be needed for period tables that do not tile their year.

## Links

- [Definition-Format](Definition-Format), [Roadmap](Roadmap), [Evidence](Evidence), [PDR](PDR)
- [`spec/definition-v1.md`, Reserved for later releases](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#reserved-for-later-releases)
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)

<!-- cspell:ignore Shrawan Akaunting -->
