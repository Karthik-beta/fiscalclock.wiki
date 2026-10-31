# ADR-0028: The anchor weekday derives from week.starts_on

A week-based year's anchor has no weekday field: its last day is always the weekday before `week.starts_on`, and its first day is always `week.starts_on`.

Last reviewed: 31 Oct 2026

## Status

**Accepted** on 31 Oct 2026 under the maintainer's delegation; may be revisited. The research documents imply this rule but never state it (contradiction D3), and the maintainer asked for the roadmap and 0.1.0 to be decided and built without them. **Built in 0.1.0.**

## Context

The IRS lets a 52/53-week tax year end on a chosen weekday that last occurs in a calendar month, or that falls nearest the last day of a calendar month. IRS Publication 538 puts it as "Whatever date this same day of the week last occurs in a calendar month, or Whatever date this same day of the week falls that is nearest to the last day of the calendar month." ([IRS Pub. 538](https://www.irs.gov/publications/p538)). The proposal's `anchor: {edge, month, day, rule}` generalises this, but it has no field for the weekday.

**Contradiction D3 (resolved).** The proposal's worked examples imply that the year-end weekday is the day before `week.starts_on`: the NRF definition starts weeks on Sunday and ends years on Saturday. The proposal never states the rule. A separate weekday field would allow a definition whose year ends on a Wednesday while its weeks start on Sunday, so the year would not consist of whole weeks. The gap analysis made a related point about an earlier draft, which had two week concepts in two places.

## Decision drivers

- A week-based year must consist of whole weeks.
- One fact in one place: the week start must not be stated twice.
- The existing worked examples (NRF, Apple, ISO 8601) must keep their meaning.

## Considered options

### Option 1: An explicit `anchor.weekday` field

Pros:

- Mirrors the IRS wording, which names a weekday.

Cons:

- Can disagree with `week.starts_on`, which needs either a validation error or a rule for which one wins.

### Option 2: Derive the anchor weekday from `week.starts_on` (chosen)

Pros:

- A disagreement cannot be written.
- Matches every worked example in the proposal.

Cons:

- A reader must know the rule to see which weekday a definition anchors on; it is not visible in the `anchor` object.
- It is a stated dependency between the `year` and `week` blocks, an exception to [ADR-0005](ADR-0005-independent-definition-blocks).

### Option 3: An explicit field that must equal the derived value

Pros:

- Visible in the definition, and checked.

Cons:

- Redundant data that every definition must repeat correctly.

## Decision

Option 2, as stated in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md) (`type: "week_based"`): the qualifying weekday for `edge: "end"` is the day before `week.starts_on`, and for `edge: "start"` it is `week.starts_on` itself. AGENTS.md design rule 2 names this as the example of a spec-stated dependency.

Examples from the spec:

- NRF 4-5-4: `{"edge": "end", "month": 1, "day": "last", "rule": "nearest"}` with `week.starts_on: "sunday"` ends years on the Saturday nearest 31 January.
- ISO 8601 week-numbering year: `{"edge": "start", "month": 1, "day": 1, "rule": "nearest"}` with `week.starts_on: "monday"`. Check C15 in [`research/verification/`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/verification/README.md) confirms this equals `date.isocalendar()` for every year from 1600 to 2399.

## Consequences

Good:

- Every week-based year has 364 or 371 days, and a 371-day year has the extra week. The property tests check this for rule-only definitions ([Testing-Strategy](Testing-Strategy)).

Bad:

- A calendar whose year-end weekday is not the day before its week start cannot be written as `week_based`. No such calendar appears in the research; if one is found, it needs a new ADR.

## Links

- [Definition-Format](Definition-Format), [Evidence](Evidence), [PDR](PDR)
- [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md)
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0023](ADR-0023-week-numbering-without-default), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)
