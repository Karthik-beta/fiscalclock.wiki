# ADR-0032: Year-rule history and transition periods

A definition can change its year rule and subdivision on a date through `exceptions.history`, each history entry can carry one transition period between the old and the new rule, year numbers may skip only at such a change, and the new label placeholder `{yy_end}` names the calendar year in which a fiscal year ends.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 15 Nov 2026 by the maintainer, in the session that planned 0.2.0; the pull request that implements it will be linked here. **Planned for 0.2** ([ADR-0031](ADR-0031-themed-releases)); not built as of 15 Nov 2026. It amends [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming) (skipped year numbers) and [ADR-0021](ADR-0021-exceptions-and-table-years-release) (the reserved name `exceptions.transitions` is not used). The normative text will be the `exceptions` section of [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md) and the matching parts of [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md); where this page and the spec disagree, the spec wins.

Implemented in: [pull request 79](https://github.com/Karthik-beta/fiscalclock/pull/79).

## Context

The research proposal's format has an `exceptions` block with `overrides`, `history` keyed by effective date, and `transitions` for short or long years. It does not give their shape. [ADR-0021](ADR-0021-exceptions-and-table-years-release) reserved the names in 0.1.0 and rejects them with `UNSUPPORTED_FEATURE`.

Three Indian companies changed their financial year end through one transition period of a length other than twelve months. Each is quoted from its annual report in [`research/filers/`](https://github.com/Karthik-beta/fiscalclock/tree/main/research/filers):

| Company | Old years | Transition | New years from | Label of the transition |
| --- | --- | --- | --- | --- |
| Procter & Gamble Hygiene and Health Care ([`pg-hygiene.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/pg-hygiene.md)) | 1 July to 30 June | 1 July 2024 to 31 March 2025, nine months, 274 days | 1 April 2025 | "2024-25" |
| Siemens Limited ([`siemens-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/siemens-india.md)) | 1 October to 30 September | 1 October 2024 to 31 March 2026, eighteen months, 547 days | 1 April 2026 | "FY 2024-26" |
| Linde India ([`linde-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/linde-india.md)) | 1 January to 31 December | 1 January 2022 to 31 March 2023, fifteen months, 455 days | 1 April 2023 | "2022-23" |

The day counts are calendar arithmetic (for example `date(2026, 4, 1) - date(2024, 10, 1)` in Python is 547 days). The Siemens Limited Secretarial Audit Report says the company "observed an eighteen-month financial year from October 2024 to 31 March 2026 which comprised of six quarters" (quoted in `siemens-india.md`), but it prints no quarter end dates. P&G Hygiene and Health Care and Linde India state no quarter structure for their transition periods.

The research notes show three facts that the format must handle:

- The transition's start is a company decision. Siemens Limited's Board approved "a one-time transitional financial year from 1 October 2024 to 31 March 2026" (quoted in `siemens-india.md`). Nothing in the old or new rule fixes that length.
- Year numbers can skip. Numbered by the calendar year of the first day, Siemens Limited's years are 2023 (October 2023 to September 2024), 2024 (the transition) and 2026 (from April 2026). No fiscal year has the number 2025. ADR-0029 rejects any skip with `YEAR_NUMBER_COLLISION`.
- The filings label each transition by the calendar years of its first and last days: "2024-25", "FY 2024-26", "2022-23". `{yy_next}` gives "FY 2024-25" for the Siemens Limited transition, which is not its label.

## Decision drivers

- Reproduce the three filings' dates and labels exactly, with cited vectors (Gate C on the [Roadmap](Roadmap#phase-2-v02)).
- No silent defaults for organisation-specific choices (design rule 10 in [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)).
- Ambiguity is an error; validation never picks a date for the user (design rule 8, [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error)).
- Keep the blocks independent, and state every dependency between them ([ADR-0005](ADR-0005-independent-definition-blocks)).
- Keep 0.1.0 definitions working: every definition that 0.1.0 accepts keeps its meaning, canonical form and `calendar_id` (both defined in [ADR-0008](ADR-0008-canonical-json-and-calendar-id)), and every successful output is byte-identical. Definitions that 0.1.0 rejected may become valid, and messages and hints may change.

## Considered options

### Where the transition goes

#### Option A: A separate `exceptions.transitions` list, matched to history entries by date

This is the shape the research proposal's names suggest.

Pros:

- Matches the proposal's field names, so readers of the proposal recognise it.
- A transition could in principle be described without a history entry.

Cons:

- A transition must be matched to a change by its dates. A transition that matches no change, or two transitions for one change, would each need a new error class.
- Validation has to cross-check two lists, and a user has to keep them in step.

#### Option B: The transition nested in its history entry (chosen)

Pros:

- Each change has at most one transition by construction, so orphan and duplicate transitions cannot be written.
- A history entry reads as one change: the date the new rule starts, the new rule, and the period that leads into it.

Cons:

- Departs from the proposal's names: there is no `exceptions.transitions` field.
- A transition cannot exist without a change of rule. None of the three filings needs that.

#### Option C: Derive the transition from the gap between the old and the new rule

Pros:

- Less to write: the transition would be whatever lies between the old rule's last year and `from`.

Cons:

- The two rules do not fix the transition's length. For a change from October to September years to April to March years, a transition that starts on 1 October 2024 can end on 31 March 2025 (six months), on 31 March 2026 (eighteen months, Siemens Limited's transition) or a year or more later, and each of these starts on a boundary of the old rule and ends the day before a boundary of the new one. Deriving the transition would pick one of them, a silent default for an organisation-specific choice, which design rule 10 forbids.
- Rejected.

#### Option D: Merge the transition into an adjacent fiscal year

The change would be written without a separate transition: the old rule's year that starts on the change point, or the new rule's year that ends the day before `from`, would be lengthened or shortened so that it runs over exactly the transition's dates, with its own subdivision.

Pros:

- Every fiscal year belongs to a regime, so there is no fiscal year outside the regimes, and "regime" alone describes the timeline.
- Rules that speak of a regime's years, such as the numbering rule and `explain`, need no separate case for a year between regimes.

Cons:

- The merged year would not be a year that its regime's rule produces, so a regime's years would no longer be exactly its rule's years, and the check that they tile time would need a special case for it.
- The merged year needs its own subdivision (Siemens Limited's has six quarters), so the format saves no field: it moves the transition's `subdivision` into the regime as an exception to the regime's own `subdivision`.
- Which adjacent year absorbs the dates is a choice the user would have to state, because the format may not pick it (design rule 10), so it adds a field instead of removing one.
- Numbers inside a regime must be consecutive. If Siemens Limited's eighteen months were merged into the new regime, its years numbered by `"start"` would be 2024 (the merged year) and 2026 inside one regime, a skip that the numbering rule rejects; as a transition, the skip lies between regimes, where it is allowed.
- The dates are the same as with a transition, so the option changes only how the definition is organised, and costs the points above.
- Rejected.

### Which blocks a history entry can change

#### Global `week` and `naming` (chosen)

An entry has `year` and `subdivision` only. `week` and `naming` stay one block each for the whole timeline.

Pros:

- One `week` rule and one set of naming schemes cover the whole timeline. Where a company writes the labels on both sides of the change in one form, one template covers them: `{yyyy}-{yy_end}` numbered by `"start"` gives P&G Hygiene and Health Care's "2024-25" (the transition) and "2025-26", and `FY {yyyy}-{yy_end}` gives Siemens Limited's "FY 2023-24" and "FY 2024-26" (both quoted in the research notes).
- Smaller format and fewer cross-block checks.
- A later ADR can add `week` to entries without changing the meaning of existing definitions.

Cons:

- A company that changed its week start or naming at the same time cannot be described in 0.2.0.
- Every scheme labels every fiscal year. A company that writes labels of different forms on the two sides of a change needs a scheme for each form, and each scheme also labels the years of the other form. Linde India labels its calendar year 2021 "FY 2021" and its transition "2022-23" (`linde-india.md`), so its definition has a second scheme, `FY {yyyy}`, for the calendar years; that scheme also labels the April 2023 to March 2024 year "FY 2023", and the `{yyyy}-{yy_end}` scheme labels 2021 "2021-21". The report prints neither label.
- It is a stated dependency between blocks: a `week_based` year in an entry takes its anchor weekday from the global `week.starts_on` ([ADR-0028](ADR-0028-anchor-weekday-from-week-start)).

#### Every block per entry

Pros:

- Covers any change.

Cons:

- No cited filing needs it, and per-entry naming would let one label mean different years in different regimes.

### Year numbers across a change

#### Keep ADR-0029: consecutive numbers everywhere

Pros:

- No change to an accepted rule.

Cons:

- Siemens Limited numbered by `"start"` skips 2025 and would be rejected; no `year_number` value gives its labels.

#### Allow a skip only at a change (chosen)

Pros:

- Siemens Limited's calendar is valid with `"start"`.
- Within one regime the 0.1.0 rule is unchanged, so a skip caused by a wrong rule is still an error.

Cons:

- A number between the first and last supported numbers can name no fiscal year, so `period`, `years` and `parse` need a rule for skipped numbers.

### How a transition gets its label

#### A per-transition label override

Pros:

- Any label a company uses can be written.

Cons:

- One fiscal year would be labelled outside the naming block, so `parse` and `format` would follow two sources, and every scheme would need its own override.

#### A new placeholder `{yy_end}` (chosen)

Pros:

- `{yyyy}-{yy_end}` with `year_number: "start"` reproduces the three filings' labels of their transitions: "2024-25", "FY 2024-26" (as `FY {yyyy}-{yy_end}`) and "2022-23".
- For every twelve-month April to March year numbered by `"start"` with `offset` 0, `{yy_end}` gives the same digits as `{yy_next}`, so one template covers the transition and the April to March years after it.

Cons:

- Users who keep `{yy_next}` get "FY 2024-25" for the Siemens Limited transition, which is not its label. Nothing warns them.
- `{yy_end}` ignores `year_number` and `offset`. With a non-zero `offset`, it no longer agrees with `{yy_next}`.
- It does not cover years before the change whose labels have another form. Linde India's calendar year 2021 is "FY 2021", so its definition needs a second scheme (see the cons of global `week` and `naming` above).

## Decision

Option B, global `week` and `naming`, a skip allowed only at a change, and `{yy_end}`.

### Shape

```json
"exceptions": {
  "history": [
    {
      "from": "2025-04-01",
      "transition": {
        "start": "2024-07-01",
        "subdivision": { "type": "calendar_months", "month_start_day": 1, "quarters": [3, 3, 3] }
      },
      "year": { "type": "fixed_date", "start": { "month": 4, "day": 1 } },
      "subdivision": { "type": "calendar_months", "month_start_day": 1, "quarters": [3, 3, 3, 3] }
    }
  ]
}
```

The dates are P&G Hygiene and Health Care's. The transition's three quarters of three months, and the April to March quarters, are **illustrative**: its annual reports print no quarter dates.

- `exceptions` is optional and has no default; `null` means absent. Absent or `null` `exceptions` is left out of the canonical form, so no `calendar_id` of a definition without exceptions changes.
- `exceptions.history` is required inside `exceptions`: an array of at least one entry, kept in order. `exceptions: {}` is `MISSING_FIELD` at `exceptions.history`, an empty array is `INVALID_VALUE`, and `null` is `INVALID_TYPE`.
- `exceptions.overrides` stays reserved: any value, `null` included, is `UNSUPPORTED_FEATURE` (planned for 0.3). `exceptions.transitions` is `UNKNOWN_FIELD`.
- A history entry has exactly `from` (required), `year` (required), `subdivision` (required) and `transition` (optional, no default; absent or `null` means none, and the canonical form writes `null`). `week` or `naming` in an entry is `UNKNOWN_FIELD`.
- Dates are `YYYY-MM-DD` strings from 0002-01-01 to 9998-12-31. A non-string is `INVALID_TYPE`; any other invalid string is `INVALID_VALUE`.
- `from` is the first day of the first fiscal year under the entry's rule. The entry's `year` and `subdivision` follow every rule of the top-level blocks, with paths prefixed `exceptions.history[i].`.
- `transition` has `start` (required, before `from`) and `subdivision` (required). Its subdivision is `calendar_months` (`type`, `month_start_day` 1 to 28, `quarters`) or `week_pattern` (`type`, `periods` of any non-zero length, `quarters`, and no `extra_week`, which is `UNKNOWN_FIELD` there). `anchored`, `stub` and `special_periods` are `UNSUPPORTED_FEATURE`; any other `type`, `"table"` included, is `INVALID_VALUE`.

### Timeline

Regime 0 is the top-level `year` and `subdivision`; history entry *i* is regime *i* + 1, in force from its `from`. The change point *c*(*i*) is `transition.start` when the entry has a transition and `from` otherwise. Regime 0's years end on or before *c*(0); a later regime's years start on or after its `from` and end on or before the next change point; a transition is one fiscal year, `[transition.start, from)`. The fiscal years are, in date order, regime 0's years, then for each entry its transition and its regime's years. Validation guarantees that they tile time. The supported range is unchanged ([ADR-0018](ADR-0018-supported-date-range)).

### Validation

Block-level checks run as for the other blocks and are reported together. They include `transition.start` on or after `from` (`INVALID_VALUE`), an empty transition `periods` (`INVALID_VALUE`) and transition `week_pattern` `quarters` that do not sum to the number of periods (`QUARTERS_SUM_MISMATCH`). Only when the definition has no block-level error do these checks run, reporting every error found:

| Condition | Code | Path |
| --- | --- | --- |
| *i* ≥ 1 and *c*(*i*) is on or before entry *i* − 1's `from` | `EXCEPTIONS_OVERLAP` (new) | the field holding *c*(*i*) |
| *c*(*i*) is not the first day of a fiscal year under the previous regime's rule | `CHANGE_NOT_ON_BOUNDARY` (new) | the field holding *c*(*i*) |
| `from` is not the first day of a fiscal year under the entry's own rule | `CHANGE_NOT_ON_BOUNDARY` | `exceptions.history[i].from` |
| Transition `calendar_months`: `month_start_day` differs from the day of `transition.start` or of `from` | `SUBDIVISION_YEAR_MISMATCH` | `...transition.subdivision.month_start_day` |
| Transition `calendar_months`, when the row above passes: `quarters` does not sum to the number of months from `transition.start` to `from` | `QUARTERS_SUM_MISMATCH` | `...transition.subdivision.quarters` |
| Transition `week_pattern`: `transition.start` is not a `week.starts_on` day, or the length is not a whole number of weeks (one error when both hold) | `SUBDIVISION_YEAR_MISMATCH` | `...transition.subdivision.type` |
| Transition `week_pattern`, when the length is whole weeks: `periods` does not sum to the number of weeks | `WEEKS_SUM_MISMATCH` | `...transition.subdivision.periods` |

"The field holding *c*(*i*)" is `exceptions.history[i].transition.start` when the entry has a transition, and `exceptions.history[i].from` otherwise. Hints may name the nearest valid dates; validation never picks one.

### Year numbers

This amends ADR-0029. For each pair of consecutive fiscal years in the supported range, under every scheme:

- If both come from the same regime's rule, the later number must be the earlier plus one, as in 0.1.0.
- Otherwise (either is a transition, or they belong to different regimes), the later number must be greater. A skip is allowed only here.

A repeat or decrease is `YEAR_NUMBER_COLLISION`; for a pair across a change, `details.years` lists the later year's number. `MAJORITY_TIE` applies to every fiscal year, transitions included, and is raised when no calendar year holds more than half the year's days. A definition without `exceptions` is numbered exactly as in 0.1.0.

### Operations

Every output keeps its 0.1.0 shape. Every definition that 0.1.0 accepts keeps its meaning, canonical form and `calendar_id`, and every successful output is byte-identical. Definitions that 0.1.0 rejected may now be valid (`exceptions`, `{yy_end}`), and some messages and hints changed (reserved features now name 0.3).

- Each fiscal year has its own subdivision, so the number of quarters, periods and weeks can differ from year to year. In a `calendar_months` transition, period *k* starts on `month_start_day` of the *k*-th month from the month of `transition.start`; in a `week_pattern` transition, periods are runs of whole weeks from `transition.start`.
- Weeks follow one rule in every fiscal year: week 1 runs from the year's first day to the day before the next `week.starts_on`, and the last week ends on the year's last day.
- `Period.weeks` is non-null exactly when the year's subdivision is `week_pattern`. `has_extra_week` is true only inside a 371-day year of a `week_based` regime, and false in every transition.
- `shift` moves along the sequence of fiscal years, not by year number.
- `period` with a skipped year number is `PERIOD_NOT_FOUND` at `year`; a number outside the first and last supported numbers is `OUT_OF_RANGE`. `years(from, to)` returns the years whose numbers lie in the range and is empty only when every number in it is skipped. A label that names only skipped numbers is `LABEL_NOT_RECOGNISED`.
- `explain` names the regime or transition a date falls in.

### `{yy_end}`

`{yy_end}` is the last two digits, zero-padded, of the calendar year in which the fiscal year's last day falls, at every level (the fiscal year's last day, not the period's). It does not depend on `year_number` or `offset`, and needs no `century_pivot` of its own. Like `{yy_next}`, it is allowed only together with `{yyyy}` or `{yy}`; alone it is `INVALID_TEMPLATE`. `parse` keeps a candidate only if the two digits match the fiscal year's actual last-day year.

## Consequences

Good:

- The three cited transitions can be written as one definition each, with their filed dates and labels.
- Every definition that 0.1.0 accepts keeps its meaning, canonical form and `calendar_id`, and every successful output is byte-identical.
- No date is chosen for the user: every change point and transition start is written in the definition.

Bad:

- Two new error codes, `EXCEPTIONS_OVERLAP` and `CHANGE_NOT_ON_BOUNDARY`, and wider meanings for `SUBDIVISION_YEAR_MISMATCH`, `QUARTERS_SUM_MISMATCH`, `WEEKS_SUM_MISMATCH` and `YEAR_NUMBER_COLLISION`.
- Quarter and period counts vary by year, so callers cannot assume four quarters or a fixed number of periods.
- The 364/371-day and 400-year properties do not apply to definitions with exceptions ([Testing-Strategy](Testing-Strategy)).
- Long transitions can have quarter, period or week indexes of 100 or more; `format` writes them in full but `parse` does not recognise them.
- A transition's internal structure is the user's choice and is **illustrative** in every cited example: Siemens Limited states six quarters but not their dates, and P&G Hygiene and Health Care and Linde India state no quarter structure.

## Links

- [Definition-Format](Definition-Format#exceptions-planned-for-02), [Semantics](Semantics), [Roadmap](Roadmap#phase-2-v02), [PDR](PDR) (FR-012)
- [`research/filers/pg-hygiene.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/pg-hygiene.md), [`research/filers/siemens-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/siemens-india.md), [`research/filers/linde-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/linde-india.md)
- The Design decisions category of Discussions does not exist yet, and no tracking issue is linked yet ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0008](ADR-0008-canonical-json-and-calendar-id), [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0028](ADR-0028-anchor-weekday-from-week-start), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming), [ADR-0031](ADR-0031-themed-releases)
