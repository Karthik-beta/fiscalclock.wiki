# ADR-0042: Dimension columns for positions, running numbers and lengths

`dimension` and `dimension_csv` gain eleven columns: `period_of_quarter`, `week_of_quarter`, `week_of_period`, `year_seq`, `quarter_seq`, `period_seq`, `week_seq`, `days_in_year`, `days_in_quarter`, `days_in_period` and `weeks_in_year`. Each one is defined for every row of every valid calendar, so the fixed columns stay never `null`.

Last reviewed: 11 Dec 2026

## Status

**Accepted** on 11 Dec 2026 by the maintainer, as recommended in [issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174). It was proposed the same day and discussed on [issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174), because the Design decisions category of Discussions does not exist yet. [Issue #175](https://github.com/Karthik-beta/fiscalclock/issues/175) builds it. The [Roadmap](Roadmap#phase-4-v04) names the columns for 0.4 and asks for an ADR that defines them.

## Context

- `dimension` returns one row per day with 21 fixed columns, followed by one `label_<scheme>_<level>` column per template. "The fixed columns are never `null`" ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#dimension)).
- Weeks follow one rule in every fiscal year. In a `fixed_date` year, week 1 and the last week may be partial, and the year has 53 or 54 weeks ([`definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#week)).
- Weeks nest inside quarters and periods only when the fiscal year's subdivision is `week_pattern`. Otherwise `children` of a quarter or period at the `week` level is `LEVEL_NOT_NESTED` ([`api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#operations)).
- A Period's `weeks` is its `days` divided by 7, and is `null` where weeks do not nest.
- Special periods hold no days, so they have no `dimension` rows. `shift` counts regular periods only ([ADR-0034](ADR-0034-special-periods)).
- In a calendar whose rule changes, the number of quarters, periods and weeks can differ from one fiscal year to the next, and year numbers can be skipped ([ADR-0032](ADR-0032-year-rule-history-and-transitions)).
- The API covers only the fiscal years that lie wholly between 0001-01-02 and 9999-12-30 ([ADR-0018](ADR-0018-supported-date-range)).
- No operation reads the clock or depends on anything but its arguments and the definition (design rules 3 and 6 in [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)).

## Decision drivers

- A day's value in any column depends only on the definition and the day, never on the range asked for. Two `dimension` calls over overlapping ranges agree on the days they share.
- The fixed columns stay never `null`, so warehouse loads need no special cases.
- Differences between running numbers mean something: consecutive periods differ by 1, as `shift` by 1 would move.
- Nothing is a silent default for an organisation-specific choice (design rule 10).

## Considered options

### Week positions where weeks do not nest

`week_of_quarter` and `week_of_period` need a meaning when a week crosses a quarter or period boundary, as it does in a `calendar_months` or `table` subdivision.

**Option A: `null` where weeks do not nest.**

- Pro: it never gives a number that could be misread as the week's position among `children`.
- Con: the fixed columns would no longer be never `null`, and a monthly calendar gets nothing.

**Option B (chosen): count week starts within the enclosing period.** The value is 1 plus the number of days *d* with *P*`.start` < *d* ≤ the day for which *d* is a week's first day, where *P* is the day's quarter or period.

- Pro: it is defined for every row.
- Pro: where weeks nest, it equals the week's position among the quarter's or period's `children`. Where they do not, it is the row number of the day in a calendar grid of that quarter or period that starts each row on `week.starts_on`.
- Con: in a non-nested calendar, two days of one week can have different `week_of_period` values across a period boundary. This is the intended reading, but it differs from `week`, which stays the position in the fiscal year.

### Running numbers (`*_seq`)

**Option C: count from the start of the requested range.**

- Con: the value of a day depends on the query, which breaks the first decision driver.

**Option D: build them from the year number,** for example `year * 100 + index`.

- Con: not contiguous, so differences are not counts of periods.
- Con: it breaks at skipped year numbers and when the number of periods changes between years.

**Option E (chosen): position in the calendar's whole sequence.** `year_seq` is the 1-based position of the day's fiscal year among the calendar's supported fiscal years. `quarter_seq`, `period_seq` and `week_seq` count the quarters, regular periods and weeks of every earlier supported fiscal year, plus the day's own `index`.

- Pro: consecutive groups differ by exactly 1, across extra weeks, changes of rule and skipped year numbers.
- Pro: it is stable for a given `calendar_id`.
- Con: the numbers are large (about 400,000 for `week_seq` near year 9999) and mean nothing on their own.
- Con: they depend on the start of the supported range, so a change to ADR-0018 would change them.
- Con: computing them for a calendar with `exceptions` needs a running total over earlier fiscal years. The implementation must keep `dimension` within its current time budget for a 400-year range.

**Option F: an epoch field in the definition.**

- Pro: users could pick a meaningful origin.
- Con: it changes the definition format and adds an organisation-specific choice that would need a required field. Deferred.

## Decision

Options B and E.

The new columns come after `week_is_extra_week` and before the `label_*` columns, in this order:

| Column | JSON type | Meaning |
| --- | --- | --- |
| `period_of_quarter` | integer | The 1-based position of the day's period among the regular periods of its quarter. |
| `week_of_quarter` | integer | 1 plus the number of week starts after the quarter's `start` up to and including the day (Option B). |
| `week_of_period` | integer | As `week_of_quarter`, within the day's period. |
| `year_seq` | integer | Option E, for years. |
| `quarter_seq`, `period_seq`, `week_seq` | integer | Option E, for quarters, regular periods and weeks. Special periods are not counted. |
| `days_in_year`, `days_in_quarter`, `days_in_period` | integer | The `days` of the day's year, quarter and period. |
| `weeks_in_year` | integer | The number of weeks in the day's fiscal year under the `week` rule: 52 or 53 in a `week_based` year, 53 or 54 in a `fixed_date` year. |

`weeks_in_year` counts week periods. It differs from a year's Period `weeks` (its `days` divided by 7), which is `null` where weeks do not nest. The spec says so next to both.

The checks that hold the definitions:

- Property tests:
  - `days_in_*` equals the number of rows in the group;
  - `*_seq` rises by exactly 1 from one group to the next;
  - `shift(p, k)` has a `*_seq` exactly `k` greater than `p`'s.
- An independent generator produces the expected values for the oracle vectors.

## Consequences

Good:

- Common calendar-table columns come from one tested definition instead of each user's own formula.
- Running numbers make trailing windows and period-over-period joins a subtraction.

Bad:

- This is a change to the result of `dimension` for valid inputs, so it is breaking. It goes in the changelog under its own heading.
  - JSON rows gain keys.
  - CSV gains columns before the label columns, so a reader that finds label columns by position must change. Readers that use the header are unaffected.
- Every `dimension` case in the 0.3.0 conformance vectors expects the old columns. When the previous release's vectors run against 0.4 they differ, and the changelog lists them, as Gate E allows.
- `DimensionRow` in both bindings and `scripts/check_binding_types.py` change with the spec.

## Links

- [Roadmap](Roadmap#phase-4-v04), [ADR-Index](ADR-Index), issues [#174](https://github.com/Karthik-beta/fiscalclock/issues/174) and [#175](https://github.com/Karthik-beta/fiscalclock/issues/175)
- Related: [ADR-0007](ADR-0007-half-open-intervals), [ADR-0018](ADR-0018-supported-date-range), [ADR-0032](ADR-0032-year-rule-history-and-transitions), [ADR-0034](ADR-0034-special-periods), [ADR-0039](ADR-0039-interoperability-release-and-quality-track)
