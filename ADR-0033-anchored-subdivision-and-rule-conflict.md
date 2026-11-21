# ADR-0033: The `anchored` subdivision and `RULE_CONFLICT`

A `week_based` year can end each period on a weekday chosen from a day in a named calendar month. Validation rejects, with `RULE_CONFLICT`, a definition whose period anchors and year anchor give different ends for any fiscal year in the supported range, and lists every such year.

Last reviewed: 21 Nov 2026

## Status

**Accepted** on 21 Nov 2026 by the maintainer, proposed in [issue #83](https://github.com/Karthik-beta/fiscalclock/issues/83). Planned for 0.3 ([ADR-0031](ADR-0031-themed-releases)). Not built. The implementation is [issue #87](https://github.com/Karthik-beta/fiscalclock/issues/87). The Design decisions category of Discussions does not exist yet, so the discussion is on issue #83 ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).

## Context

The PDR asks for two features that have no design:

- FR-007: "`anchored` subdivision: each period ends by an anchor rule applied to each calendar month (broadcast calendar)."
- FR-014: "`RULE_CONFLICT` (two rules imply different dates for one boundary, listing the years affected)."

Two calendars in the research need them:

- **The broadcast calendar.** "The standard broadcast week starts on Monday and ends on Sunday. The standard broadcast month ends on the last Sunday of the calendar month." ([TVB](https://www.tvb.org/research-measurement-analytics/research/tv-programming/broadcast-calendar-nielsen-survey-dates/), quoted on the [Analysis](Analysis) page). Months are 4 or 5 weeks, in no fixed pattern: 2024 runs 4-4-5 in every quarter, while 2029's quarters are 12, 13, 14 and 13 weeks (checks C10 to C14 on the [Evidence](Evidence) page). A `week_pattern` cannot express it, because its pattern is the same every year.
- **Care.com.** Its fiscal 2019 10-Q gives the year end as "the Saturday in December closest and prior to December 31" and quarter ends "on the Saturday that falls closest to the last day of the third month" ([Analysis](Analysis)). Read as "on or before 31 December", the two rules give different fourth-quarter ends in 2020, 2021 and 2025 to 2027 within 2019 to 2028 (C16). Read strictly, 2022 also diverges (C17). This is contradiction D11 on the [PDR](PDR#open-questions). Care.com has used a calendar year since fiscal 2019, so the rules are a test case, not Care.com's current calendar.

## Decision drivers

- Reproduce the broadcast months and Care.com's quarter rule as data, with no new weekday field ([ADR-0028](ADR-0028-anchor-weekday-from-week-start)).
- No silent defaults (design rule 10). A rule that cannot hold for some year is an error, never a silent adjustment (design rule 8, [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error)).
- Keep the blocks independent ([ADR-0005](ADR-0005-independent-definition-blocks)); `RULE_CONFLICT` must not depend on naming.
- Every definition 0.2.0 accepts keeps its meaning.

## Considered options

### Shape of the subdivision

#### Option A: One anchor per period (`periods: [{month, day, rule}, …]`)

Pros:

- Each period can use its own day and rule.

Cons:

- Twelve copies of the same day and rule for the broadcast calendar. No calendar in the research varies them by period.

#### Option B: A list of target months and one shared anchor (chosen)

```json
"subdivision": {
  "type": "anchored",
  "months": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
  "anchor": { "day": "last", "rule": "last" },
  "quarters": [3, 3, 3, 3]
}
```

Pros:

- The broadcast calendar is one line of months and one anchor. Care.com's quarters are `"months": [3, 6, 9, 12]` with `"rule": "nearest"`.
- The months are explicit, so nothing is inferred from the year rule.

Cons:

- A calendar whose periods use different anchor days cannot be written. A later `anchor` per entry could be added without changing this shape's meaning.

#### Option C: Derive the target months from the year's anchor month

Pros:

- No `months` field.

Cons:

- The month that holds a year's first or last day is not always the anchor month (a "nearest" rule can end a December-anchored year on 2 January), so the derivation would need a rule of its own. Rejected for being a hidden rule.

### What happens when the period anchors and the year anchor disagree

#### Option 1: The last period ends on the year's last day, whatever its anchor says

Pros:

- Every definition is valid.

Cons:

- Silently overrides a rule the user wrote. Care.com's 2025 fourth quarter would end on 27 December 2025, although its quarter rule gives 3 January 2026. Rejected under design rule 8.

#### Option 2: `RULE_CONFLICT` at validation, listing every affected year (chosen)

Pros:

- Matches FR-014. The user sees every year where the two rules disagree and decides which rule is wrong.

Cons:

- Validation must compute every fiscal year in the supported range, as it already does for year numbering.

#### Option 3: `RULE_CONFLICT` only when an operation reaches a conflicting year

Pros:

- Cheaper validation.

Cons:

- A definition would be valid or not depending on the dates asked about. Rejected.

## Decision

Option B for the shape and Option 2 for conflicts.

### Shape

`subdivision.type: "anchored"` has three required fields and no others:

| Field | Type | Meaning |
| --- | --- | --- |
| `months` | array of 4 or 12 integers, each 1–12 | The calendar month that holds each period's target date, in period order. |
| `anchor` | object `{day, rule}` | `day` is 1–28 or `"last"`; `rule` is `"last"`, `"first"` or `"nearest"`, with the meanings they have in a `week_based` year's anchor. It has no `month` and no `edge`. |
| `quarters` | array of 4 integers | As for the other subdivisions; it must sum to the length of `months` (`QUARTERS_SUM_MISMATCH`). With 4 months it is `[1, 1, 1, 1]`. |

`day` stops at 28 so that every month has it; "last" covers month ends. `extra_week` is not a field of this subdivision (`UNKNOWN_FIELD`): a 53-week year's extra week falls into whichever period its anchors make longer.

`anchored` is valid only inside a `week_based` year, at the top level and in a history entry. Inside a `fixed_date` year, and as a transition's subdivision, it is `UNSUPPORTED_COMBINATION`. `stub` and `special_periods` follow their own ADRs.

### Meaning

For each fiscal year, with *n* the length of `months`:

1. Target 1 is the first date on or after the fiscal year's first day that falls in month `months[0]` on day `anchor.day`. Target *k* is the first such date in month `months[k − 1]` after target *k* − 1.
2. Period *k* ends on the weekday chosen from target *k* by `anchor.rule`. The qualifying weekday is the day before `week.starts_on`, as for `edge: "end"` in [ADR-0028](ADR-0028-anchor-weekday-from-week-start), so every period ends where a week ends.
3. Period 1 starts on the fiscal year's first day; period *k* starts on the day after period *k* − 1 ends.

### `RULE_CONFLICT`

A fiscal year conflicts when its period *n* does not end on the fiscal year's last day, or when any period would be empty or would end before it starts. Validation checks every fiscal year of the regime in the supported range. If any conflicts, it reports one `RULE_CONFLICT` error at `subdivision.anchor` (prefixed for a history entry) with every conflicting year in `details`:

```json
{"years": [{"start": "2024-12-29", "end_exclusive": "2025-12-28", "subdivision_end_exclusive": "2026-01-04"}]}
```

Years are identified by their dates, not by year numbers, so the check does not depend on `naming` and runs in the cross-block stage. This example is the Care.com year that check C16 finds for 2025, read inclusively.

### D11

D11 asked which reading of "closest and prior to December 31" the Care.com vector encodes. Both readings can be written as data, so the format does not choose:

- Inclusive (on or before 31 December): year anchor `{ "month": 12, "day": "last", "rule": "last", "edge": "end" }`.
- Strict (before 31 December): `{ "month": 12, "day": 30, "rule": "last", "edge": "end" }`.

The Gate D vector uses the inclusive reading and says so, because C16 uses it. Its expected years cover the whole supported range and come from an extension of the C16 script, not from fiscalclock. D11 is resolved.

## Consequences

Good:

- The broadcast calendar and Care.com's rules can be written, and the disagreement in Care.com's rules is an error with every affected year listed.
- No new weekday field and no change to any accepted definition.

Bad:

- One more cross-block check that walks every fiscal year. A definition that conflicts in thousands of years returns thousands of entries in `details`.
- Periods with different anchor days per month cannot be written.

What 0.3 must implement (issue #87):

- The shape, meaning and validation above in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md), and `RULE_CONFLICT` in the catalogue in [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md).
- An independent generator for anchored periods, built on checks C10 to C14, and the cited Care.com vector expecting `RULE_CONFLICT`.

## Links

- [PDR](PDR) FR-007, FR-014 and D11; [Analysis](Analysis); [Evidence](Evidence) C10 to C17
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0028](ADR-0028-anchor-weekday-from-week-start), [ADR-0031](ADR-0031-themed-releases)
