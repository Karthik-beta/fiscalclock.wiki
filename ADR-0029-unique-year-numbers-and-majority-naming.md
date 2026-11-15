# ADR-0029: Year numbers must be unique; majority naming in 0.1.0

Every naming scheme must give consecutive fiscal years consecutive numbers across the supported range, and 0.1.0 includes `majority` year numbering for calendars where `start` and `end` cannot do that.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026 under the maintainer's delegation; may be revisited. The research documents list `majority` as a `year_number` value but do not say whether year numbers must be unique, and the maintainer asked for the roadmap and 0.1.0 to be decided and built without them. **Built in 0.1.0.**

**Amended by [ADR-0032](ADR-0032-year-rule-history-and-transitions)** (Accepted, 15 Nov 2026), for 0.2: in a definition with `exceptions.history`, a year number may skip, and only skip, between two fiscal years separated by a change of rule (one of them a transition, or the two under different rules). Within one rule, numbers stay consecutive as decided below, and a definition without `exceptions` is numbered exactly as in 0.1.0. The evidence is Siemens Limited, whose years numbered by start year run 2023, 2024 (an eighteen-month transition) and 2026.

## Context

Year numbers come only from the naming scheme, never inferred: the proposal's edge-case table notes that a year starting on 28 December can be named either way. A scheme numbers a fiscal year by the calendar year of its first day (`start`), of its last day (`end`), or that holds more than half of its days (`majority`), plus an optional `offset`.

With `start` or `end`, a week-based year boundary that can fall on either side of 1 January gives two fiscal years the same number, or skips one. [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#year-numbers-must-be-unique) gives the example: ISO week years numbered by `start` give both the year starting Monday 1 January 2018 and the year starting Monday 31 December 2018 the number 2018. A label such as "FY2018" would then name two different years, and `parse` could never return one answer.

## Decision drivers

- A label must identify exactly one fiscal year ([ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error)).
- Collisions must be caught at validation, over the whole range, not when a user happens to hit the year.
- Calendars like the ISO week year must still be expressible.

## Considered options

### Option 1: Allow collisions; let `parse` report ambiguity

Pros:

- No extra validation.

Cons:

- Coordinates `(level, year, index)` use the year number, so two years with one number break `period` lookups, not only labels.

### Option 2: Reject collisions and skips at validation; offer `majority` (chosen)

Pros:

- Every valid definition has unique, consecutive year numbers, checked for every fiscal year in the supported range.
- `majority` numbers the ISO week year correctly, as the spec's example requires.

Cons:

- Validation must compute every fiscal year's boundaries, so it runs only once the rest of the definition is valid.
- `majority` can tie when a fiscal year has exactly half its days in each of two calendar years, which needs its own error.

### Option 3: Defer `majority` to a later release

Pros:

- Smaller 0.1.0.

Cons:

- Week-based calendars whose boundary crosses 1 January, including the ISO week year and the proposal's broadcast example, which uses `majority`, would have no valid numbering in 0.1.0.

## Decision

Option 2. As specified in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#year-numbers-must-be-unique):

- `YEAR_NUMBER_COLLISION` when two fiscal years get the same number or a number is skipped, under any scheme. `details.years` lists up to five affected year numbers, and the hint suggests a `year_number` that works.
- `MAJORITY_TIE` when a `majority` scheme meets a fiscal year split evenly between two calendar years. A scheme with a tie is not also reported for collisions.
- The path is `naming.schemes.<name>.year_number`.

`year_number: "table"`, used by the proposal's Nepal example, is reserved for 0.2 and rejected with `UNSUPPORTED_FEATURE`.

Note added 15 Nov 2026: [ADR-0031](ADR-0031-themed-releases) moved table years and the other reserved features to 0.3, so the reserved value's planned release is now 0.3. [ADR-0022](ADR-0022-table-years-with-period-boundaries) drops `year_number: "table"`: when table years ship, the value becomes `INVALID_VALUE`, and table years are numbered by `naming` and `offset` like any other year. [ADR-0032](ADR-0032-year-rule-history-and-transitions) amends this decision: a number may skip at a change of rule, and only there.

## Contradictions

- **D2 (resolved).** The proposal's Nepal example uses `year_number: "table"`, which its block table does not list. [ADR-0022](ADR-0022-table-years-with-period-boundaries) (Accepted, 1 Nov 2026) drops it: table years are numbered by `naming` and `offset` like any other year.
- **D10 (open).** Several naming claims in the proposal have no primary source: Thai government years in the Buddhist Era (CE + 543), "many Japanese companies" naming April to March years by start year, and "FY 2025-26" being common in the UK and Australia. They are **unverified** and appear on the [Evidence](Evidence) page as open questions. The proposal also calls the April 2025 to March 2026 year both FY 2025-26 and AY 2026-27 in Indian income tax. The evidence shows AY 2026-27 is the year after FY 2025-26, in which that year's income is assessed, not a second name for the same dates, and that "assessment year" was replaced by "tax year" from 1 April 2026 ([Evidence](Evidence)). None of this changes the uniqueness rule, but the proposal's India example is **illustrative**.

## Consequences

Good:

- A label or coordinate always names one fiscal year in a valid definition.
- Errors name the colliding years and suggest a fix.

Bad:

- Validation over the whole range costs more than per-block checks; it runs once per definition.
- Users with `start` numbering on a boundary near 1 January must switch to `majority` or `end`, even if their organisation describes its years differently. If such a calendar is found, it needs explicit numbering, such as table year numbers in 0.2. (Note added 15 Nov 2026: [ADR-0031](ADR-0031-themed-releases) moved table years to 0.3, and [ADR-0022](ADR-0022-table-years-with-period-boundaries) numbers table years by `naming` and `offset`, not by a `year_number: "table"` value.)

## Links

- [Definition-Format](Definition-Format), [Semantics](Semantics), [Evidence](Evidence)
- [`spec/definition-v1.md`, Year numbers must be unique](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#year-numbers-must-be-unique), [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error-catalogue)
- Related: [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0028](ADR-0028-anchor-weekday-from-week-start)
