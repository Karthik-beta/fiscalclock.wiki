# ADR-0038: `exceptions.overrides` is deferred

`exceptions.overrides` stays reserved and is not scheduled for any release, because its meaning was never defined and every cited calendar that changes is covered by `exceptions.history` or, from 0.3, by `table` years.

Last reviewed: 21 Nov 2026

## Status

**Accepted** on 21 Nov 2026 by the maintainer, proposed in [issue #83](https://github.com/Karthik-beta/fiscalclock/issues/83). [Issue #91](https://github.com/Karthik-beta/fiscalclock/issues/91) keeps only the Gate D close-out. The discussion is on issue #83, because the Design decisions category of Discussions does not exist yet.

## Context

The research proposal's `exceptions` block has `overrides`, `history` and `transitions`, without saying what an override changes ([ADR-0021](ADR-0021-exceptions-and-table-years-release)). [ADR-0032](ADR-0032-year-rule-history-and-transitions) built `history`, with transitions nested in it. `overrides` is still reserved: any value is `UNSUPPORTED_FEATURE`.

The calendars the research cites need:

- A change of year rule on a date, with one transition period: P&G Hygiene and Health Care, Siemens Limited, Linde India and Thomas Cook (India), written with `exceptions.history` since 0.2.0 ([filer records](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/README.md)).
- Years with no rule at all, listed one by one: Nepal and ERP period tables, written with `table` years from 0.3 ([ADR-0022](ADR-0022-table-years-with-period-boundaries)).

None needs one year, or one year's subdivision, changed inside an otherwise unchanged rule.

## Decision drivers

- Every behaviour is backed by cited evidence.
- No second way to write what `history` or `table` already writes.

## Considered options

### Option 1: Define overrides as a replacement for one fiscal year's dates or subdivision

Pros:

- Covers a one-off correction to a single year.

Cons:

- No cited calendar needs it, and it overlaps `history` (a change and a change back) and `table` years.

### Option 2: Defer, unscheduled, until a cited calendar needs it (chosen)

Pros:

- No semantics without a use, and the name stays reserved for a later design.

Cons:

- The proposal's third `exceptions` field stays unbuilt.

## Decision

Option 2. `exceptions.overrides` stays reserved and rejected with `UNSUPPORTED_FEATURE`, with a hint saying it is not scheduled. A new ADR defines it if a cited calendar needs a one-year correction that `history` and `table` cannot write.

## Consequences

Good:

- 0.3 ends with Gate D instead of a feature with no evidence.

Bad:

- [ADR-0005](ADR-0005-independent-definition-blocks) and the [ADR-Index](ADR-Index) list `exceptions.overrides` for 0.3; they are updated to say it is not scheduled.

## Links

- [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0032](ADR-0032-year-rule-history-and-transitions); [Roadmap](Roadmap)
