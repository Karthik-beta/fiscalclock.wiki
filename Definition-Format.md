# Definition-Format

A fiscalclock calendar is one JSON definition made of five independent blocks, and this page explains each field, the validation codes and four worked definitions.

Last reviewed: 6 Dec 2026, against the spec as released in 0.3.0

The normative text is [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md). This page explains it and adds the history behind it. Where the two disagree, the spec wins; please report the difference through the documentation issue form linked in the footer.

## Status of each part

| Part | Status |
| --- | --- |
| `year` types `fixed_date` and `week_based`; `calendar_months` and `week_pattern` subdivisions; the `week` block with `contains_start`; naming schemes with `start`, `end` and `majority` | **Built in 0.1.0.** |
| `exceptions.history` with transition periods, the label placeholder `{yy_end}`, and year numbers that skip at a change | **Built in 0.2.0** ([ADR-0032](ADR-0032-year-rule-history-and-transitions)). |
| `table` years and subdivision | **Built in 0.3.0** ([ADR-0022](ADR-0022-table-years-with-period-boundaries)). |
| `anchored` subdivision, `stub` in a `week_pattern` subdivision, special periods, eras | **Built in 0.3.0** ([ADR-0033](ADR-0033-anchored-subdivision-and-rule-conflict), [ADR-0024](ADR-0024-stub-semantics), [ADR-0034](ADR-0034-special-periods), [ADR-0037](ADR-0037-eras-and-templates-ambiguous)). |
| Other extra-week placements, `first_full` numbering, `exceptions.overrides`, `stub` outside a `week_pattern` subdivision | **Not scheduled**. Rejected with `UNSUPPORTED_FEATURE`, so a definition is never silently misread; see [Reserved features](#reserved-features). |

The decision to keep the blocks separate is [ADR-0005](ADR-0005-independent-definition-blocks). The decision to have no built-in calendars is [ADR-0004](ADR-0004-calendar-as-data-no-presets).

## Top level

| Field | Required | Meaning |
| --- | --- | --- |
| `spec_version` | yes | Must be `1`. Any other value gives `UNSUPPORTED_SPEC_VERSION`, and that is then the only error reported. |
| `$schema` | no | Ignored by the engine and left out of the canonical form. |
| `year` | yes | How the year is bounded. |
| `week` | yes | How weeks run. |
| `subdivision` | yes | How the year splits into quarters and periods. |
| `naming` | yes | How years and periods are numbered and labelled. |
| `exceptions` | no, no default | Changes of the year rule on given dates, built in 0.2.0; see [`exceptions`](#exceptions). |

Unknown fields give `UNKNOWN_FIELD`, missing required fields `MISSING_FIELD`, and wrong JSON types `INVALID_TYPE`. A repeated key in any object gives `INVALID_JSON`, because RFC 8259 leaves the meaning of a repeated key to the parser. Weekdays are lower-case English names (`monday` to `sunday`); months are integers 1 to 12.

## `year`

### Fixed-date years

`type: "fixed_date"` starts every fiscal year on the same month and day.

| Field | Required | Meaning |
| --- | --- | --- |
| `start.month` | yes | Month the year starts in, 1 to 12. |
| `start.day` | yes | Day of that month, 1 to 31. |
| `short_month` | when `start.day` is 29 or more | `clamp` uses the month's last day when the day does not exist; `next` uses the first day of the following month. |

A start day of 29 to 31 without `short_month` gives `SHORT_MONTH_POLICY_MISSING`. A `short_month` with a start day of 28 or less gives `INVALID_VALUE`, because it would never apply.

### Week-based years

`type: "week_based"` builds the year from whole weeks, with its boundary fixed by an anchor rule. Every such year has 364 or 371 days, and a 371-day year has an extra week.

| Field | Required | Meaning |
| --- | --- | --- |
| `anchor.edge` | yes | `end` fixes the year's last day; `start` fixes its first day. |
| `anchor.month` | yes | Month of the target date. |
| `anchor.day` | yes | 1 to 28, or `"last"` for the month's last day. Days 29 to 31 give `INVALID_VALUE` with a hint to use `"last"`. |
| `anchor.rule` | yes | `last`: the latest qualifying weekday on or before the target date. `first`: the earliest on or after it. `nearest`: the one closest to it. |

The anchor has no weekday field. The qualifying weekday for `edge: "end"` is the day before `week.starts_on`, and for `edge: "start"` it is `week.starts_on` itself ([ADR-0028](ADR-0028-anchor-weekday-from-week-start)). The `last` and `nearest` rules follow the two 52-53-week rules in [IRS Publication 538](https://www.irs.gov/publications/p538); `first` and `edge: "start"` are fiscalclock's generalisation.

### Table years

`type: "table"` lists year boundaries explicitly, for calendars that follow no rule, and `subdivision.type: "table"` lists period boundaries, in any year type ([ADR-0022](ADR-0022-table-years-with-period-boundaries)). Built in 0.3.0 ([pull request 96](https://github.com/Karthik-beta/fiscalclock/pull/96)). `boundaries` is a list of dates, year numbers come from `naming`, and a rule with a table produces only the fiscal years its table covers.

## `week`

| Field | Required | Meaning |
| --- | --- | --- |
| `starts_on` | yes | First day of every week at every level. |
| `numbering` | yes | `contains_start`. `first_full` is reserved and not scheduled ([ADR-0036](ADR-0036-first-full-week-numbering-deferred)). |

`numbering` has no default ([ADR-0023](ADR-0023-week-numbering-without-default)).

- In a week-based year, week 1 starts on the year's first day, every week has 7 days, and weeks run 1 to 52 or 1 to 53.
- In a fixed-date year with `contains_start`, week 1 runs from the year's first day to the day before the next `starts_on`, so it can have 1 to 7 days. The last week can also be partial, and a year has 53 or 54 weeks.

## `subdivision`

### Calendar months

`type: "calendar_months"` is valid only inside a fixed-date year; inside a week-based year it gives `UNSUPPORTED_COMBINATION`.

| Field | Required | Meaning |
| --- | --- | --- |
| `month_start_day` | yes | Day each fiscal month starts. Must equal `year.start.day`, otherwise `SUBDIVISION_YEAR_MISMATCH`. |
| `quarters` | yes | Periods per quarter, in order. Must sum to 12, otherwise `QUARTERS_SUM_MISMATCH`. |

### Week patterns

`type: "week_pattern"` is valid inside a week-based year, and from 0.3.0 inside a fixed-date year with `stub` (see [Stub years](#stub-years)). Inside a fixed-date year without `stub` it gives `MISSING_FIELD` at `subdivision.stub`, and inside a table year `UNSUPPORTED_COMBINATION`.

| Field | Required | Meaning |
| --- | --- | --- |
| `periods` | yes | 4, 12 or 13 positive integers: weeks per period (four entries give one period per quarter, from 0.3.0). Must sum to 52 (`WEEKS_SUM_MISMATCH`); another length is `INVALID_VALUE`. |
| `quarters` | yes | Periods per quarter. Must sum to the number of periods (`QUARTERS_SUM_MISMATCH`). |
| `extra_week.period` | in a week-based year | The period that gains the extra week as its last week. Missing `extra_week` in a week-based year is `EXTRA_WEEK_MISSING`; a period outside the pattern is `EXTRA_WEEK_OUT_OF_RANGE`. In a stub year, which has no 53rd week, `extra_week` is `UNSUPPORTED_COMBINATION`. |
| `stub.anchor` | in a fixed-date year | `month`, `day` (1 to 28 or `"last"`) and `rule` (`last`, `first` or `nearest`), as in a week-based year's anchor but without `edge`. `stub` inside a week-based year is `STUB_WITHOUT_FIXED_YEAR`. |
| `stub.absorb` | with `stub` | `"first_and_last"`, the only value in spec version 1. |

`extra_week` is required because every week-based rule produces 53-week years: 71 in every 400 years for all 168 `last` and `nearest` rules (checks C01 and C02 in [`research/verification/`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/verification/README.md)).

A quarter's length comes only from its periods. No rule assumes 13-week quarters, so Costco-style quarters of 3, 3, 3 and 4 periods are expressible.

#### Stub years

A fixed-date year with a `week_pattern` subdivision and `stub` is a stub year ([ADR-0024](ADR-0024-stub-semantics), built in 0.3.0). Period 1 runs from the year's first day to the week end that `stub.anchor` picks; the middle periods have exactly their listed weeks; the last period runs to the year's last day. So the first and last periods absorb the partial weeks, and `weeks` is `null` for every period of a stub year. A stub period that is empty or differs from its listed length by seven days or more in any supported year gives `STUB_OUT_OF_BOUNDS`. The cited vector [`vishay-10q-quarter-ends.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/vishay-10q-quarter-ends.json) checks a stub calendar against Vishay's reported quarter ends; the anchor in it is **illustrative**, because the filings give dates, not the rule.

### Anchored periods

`type: "anchored"` (built in 0.3.0, [ADR-0033](ADR-0033-anchored-subdivision-and-rule-conflict)) ends each period where an anchor rule applied to a calendar month puts it, so a period's number of weeks can change from year to year. It is valid only inside a week-based year; elsewhere it gives `UNSUPPORTED_COMBINATION`.

| Field | Required | Meaning |
| --- | --- | --- |
| `months` | yes | 4 or 12 calendar months, one per period, holding each period's target date. |
| `anchor` | yes | `day` (1 to 28 or `"last"`) and `rule` (`last`, `first` or `nearest`); no `month` or `edge`. |
| `quarters` | yes | Periods per quarter, summing to the length of `months`. |

There is no `extra_week`: a 53-week year's extra week falls in whichever period its anchors make longer. If the last period does not end on the year's last day, or a period is empty, in any supported year, validation gives `RULE_CONFLICT` with every such year in `details`. The broadcast calendar is the usual example; the cited vector [`care-com-10q-rule-conflict.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/care-com-10q-rule-conflict.json) shows a filer's year and quarter rules disagreeing.

### Special periods

`subdivision.special_periods` (built in 0.3.0, [ADR-0034](ADR-0034-special-periods)) adds 1 to 4 ERP adjustment periods after the last regular period of every year. Each holds no day: its `start` and `end_exclusive` are both the year's `end_exclusive`, so the regular periods still tile the year. It is allowed in `calendar_months`, `week_pattern` and `anchored` subdivisions, and gives `UNSUPPORTED_COMBINATION` in a `table` subdivision or a transition. Absent or `null` means none, and the canonical form then leaves it out, so `calendar_id` is unchanged from 0.2.0.

## `naming`

| Field | Required | Meaning |
| --- | --- | --- |
| `default` | yes | The scheme used for coordinates and for `format` when no scheme is named. Must be a key of `schemes` (`DEFAULT_SCHEME_MISSING`). |
| `schemes` | yes | One or more named schemes. Names match `^[a-z][a-z0-9_]{0,31}$`. |

Each scheme:

| Field | Required | Meaning |
| --- | --- | --- |
| `year_number` | yes | `start`, `end` or `majority`: the calendar year of the fiscal year's first day, of its last day, or that holds more than half its days. `table` is `INVALID_VALUE` from 0.3.0: table years are numbered by these rules too. |
| `offset` | no, default 0 | Added to the year number, between -1,000,000,000 and 1,000,000,000. |
| `century_pivot` | when a template uses `{yy}` without `{yyyy}` | Resolves two-digit years when parsing. Missing gives `CENTURY_PIVOT_MISSING`. |
| `templates` | yes | Label templates keyed by `year`, `quarter`, `period` and `week`. At least one. |
| `eras` | no | Era names for `{era}` and `{era_year}`, built in 0.3.0; see [Eras](#eras). |

`year_number` has no default ([ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)). Templates use the placeholders `{yyyy}`, `{yy}`, `{yy_next}`, `{q}`, `{pp}` and `{ww}`. 0.2 adds `{yy_end}`, the last two digits of the calendar year in which the fiscal year's last day falls, whatever `year_number` and `offset` say; like `{yy_next}`, it needs `{yyyy}` or `{yy}` in the same template ([ADR-0032](ADR-0032-year-rule-history-and-transitions)). `FY {yyyy}-{yy_end}` with `year_number: "start"` gives "FY 2024-26" for Siemens Limited's eighteen-month transition, and for a twelve-month April to March year with `offset` 0 it gives the same digits as `{yy_next}`. Every template must contain a year placeholder, and a quarter, period or week template must contain its index placeholder; otherwise `INVALID_TEMPLATE`.

Validation numbers every fiscal year in the supported range under every scheme. It rejects a scheme that gives two years the same number or skips one (`YEAR_NUMBER_COLLISION`), except that from 0.2 a number may skip at a change of rule ([ADR-0032](ADR-0032-year-rule-history-and-transitions)), and a `majority` scheme where some year has no calendar year that holds more than half of its days (`MAJORITY_TIE`); for a year of at most 371 days, that means exactly half its days in each of two calendar years. [Semantics](Semantics#year-numbering) explains why.

### Eras

A scheme's `eras` (built in 0.3.0, [ADR-0037](ADR-0037-eras-and-templates-ambiguous)) labels fiscal years by era and year within the era, such as 令和8年度 for the Japanese fiscal year from 1 April 2026. It has `year_one`, the text `{era_year}` writes for an era's first year (for example `"元"`, or `"1"` for the digit), and `list`, the eras in order, each with `name`, `year_one` (the year number whose era year is 1) and `first_year` (the first year number the era labels). A fiscal year before the first era has none, and `format` with `{era}` returns `ERA_NOT_DEFINED`. Year numbers stay unique, because eras only change how a number is written. The cited vector [`japan-era-fiscal-years.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/japan-era-fiscal-years.json) covers Nagoya's renaming of the 2019 fiscal year at the era change.

## `exceptions`

`exceptions` describes a calendar whose year rule changes on a date, with an optional transition period between the old rule and the new one. The design is [ADR-0032](ADR-0032-year-rule-history-and-transitions) (Accepted, 15 Nov 2026), and it is built in 0.2.0.

| Field | Required | Meaning |
| --- | --- | --- |
| `history` | yes | One or more history entries, in date order; the order is kept. `exceptions: {}` gives `MISSING_FIELD` at `exceptions.history`, an empty array `INVALID_VALUE`, and `null` `INVALID_TYPE`. |
| `overrides` | no | Reserved and not scheduled ([ADR-0038](ADR-0038-exceptions-overrides-deferred)). Any value, `null` included, gives `UNSUPPORTED_FEATURE`. |

`exceptions` itself is optional with no default, and `null` means absent. When it is absent or `null` it is left out of the canonical form, so the canonical form and `calendar_id` of a definition without `exceptions` stay as in 0.1.0. There is no `exceptions.transitions` field, although the research proposal names one: a transition belongs to the history entry it leads into, and `exceptions.transitions` gives `UNKNOWN_FIELD`.

### History entries

| Field | Required | Meaning |
| --- | --- | --- |
| `from` | yes | The first day of the first fiscal year under the entry's rule. |
| `year` | yes | The year rule from `from` on, with every field and check of the top-level `year`. |
| `subdivision` | yes | The subdivision of those years, with every field and check of the top-level `subdivision`. |
| `transition` | no, no default | A transition period that ends the day before `from`. Absent or `null` means none; the canonical form writes `null`. |

Dates in `exceptions` are `YYYY-MM-DD` strings from 0002-01-01 to 9998-12-31. A value that is not a string gives `INVALID_TYPE`, and any other invalid string `INVALID_VALUE`. Errors in an entry's `year` and `subdivision` have the top-level path prefixed with `exceptions.history[i].`, for example `exceptions.history[0].subdivision.month_start_day`.

An entry has no `week` or `naming` field (`UNKNOWN_FIELD`): there is one `week` block and one `naming` block for the whole calendar. A `week_based` year in an entry takes its anchor weekday from the top-level `week.starts_on`, as a top-level one does ([ADR-0028](ADR-0028-anchor-weekday-from-week-start)).

### Transitions

A transition is one fiscal year, from `transition.start` up to the day before `from`.

| Field | Required | Meaning |
| --- | --- | --- |
| `start` | yes | The transition's first day. On or after `from` gives `INVALID_VALUE`. |
| `subdivision` | yes | `calendar_months` or `week_pattern`, with the fields below. |

- `calendar_months`: `type`, `month_start_day` (1 to 28) and `quarters`. `month_start_day` must be the day of both `transition.start` and `from` (`SUBDIVISION_YEAR_MISMATCH`), and `quarters` must sum to the number of months from `transition.start` to `from` (`QUARTERS_SUM_MISMATCH`).
- `week_pattern`: `type`, `periods` (one or more positive integers, any number of them) and `quarters`. There is no `extra_week` (`UNKNOWN_FIELD`). The transition must start on a `week.starts_on` day and last whole weeks (`SUBDIVISION_YEAR_MISMATCH`), `periods` must sum to its number of weeks (`WEEKS_SUM_MISMATCH`), and `quarters` must sum to the number of periods (`QUARTERS_SUM_MISMATCH`).
- `type: "anchored"` and `special_periods` give `UNSUPPORTED_COMBINATION`, because a transition has no year anchor; `stub` gives `UNSUPPORTED_FEATURE`; any other `type`, `"table"` included, gives `INVALID_VALUE`.

A transition has no `year` block, so either subdivision type is allowed whatever the rules on each side.

### Timeline and change checks

The top-level `year` and `subdivision` are in force first; each history entry's rule is in force from its `from`. An entry's change point is its `transition.start` when it has a transition, and its `from` otherwise. The fiscal years are, in date order: the top-level rule's years up to the first change point, then for each entry its transition (if any) and its own rule's years up to the next change point. Each fiscal year uses its own subdivision, so the number of quarters, periods and weeks can differ from year to year.

Once every block is otherwise valid, validation checks that these years tile time:

| Problem | Code |
| --- | --- |
| A change point is on or before the previous entry's `from` | `EXCEPTIONS_OVERLAP` |
| A change point is not the first day of a fiscal year under the previous rule, or `from` is not the first day of a fiscal year under the entry's own rule | `CHANGE_NOT_ON_BOUNDARY` |

Both codes are new in 0.2. The error is at the field that holds the date, and the hint can name the nearest valid dates; validation never picks a date for you.

### Year numbers across a change

Within one rule, numbers must still be consecutive, as in 0.1.0. Across a change, each fiscal year's number must be greater than the one before, and a skip is allowed only there. Siemens Limited, numbered by `start`, runs 2023 (1 October 2023 to 30 September 2024), 2024 (the eighteen-month transition) and 2026 (from 1 April 2026), with no year 2025 ([`siemens-india.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/siemens-india.md)). A repeat or a decrease is `YEAR_NUMBER_COLLISION`.

### Example: P&G Hygiene and Health Care

Procter & Gamble Hygiene and Health Care Limited changed from 1 July to 30 June years to 1 April to 31 March years through a nine-month year "2024-25" from 1 July 2024 to 31 March 2025 ([`pg-hygiene.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/filers/pg-hygiene.md)).

```json
{
  "spec_version": 1,
  "year": { "type": "fixed_date", "start": { "month": 7, "day": 1 } },
  "week": { "starts_on": "monday", "numbering": "contains_start" },
  "subdivision": { "type": "calendar_months", "month_start_day": 1, "quarters": [3, 3, 3, 3] },
  "naming": { "default": "fy", "schemes": { "fy": { "year_number": "start", "templates": { "year": "{yyyy}-{yy_end}" } } } },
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
}
```

| Year number | Fiscal year | First day | Last day | Days | Label |
| --- | --- | --- | --- | --- | --- |
| 2023 | July to June rule | 2023-07-01 | 2024-06-30 | 366 | 2023-24 |
| 2024 | Transition | 2024-07-01 | 2025-03-31 | 274 | 2024-25 |
| 2025 | April to March rule | 2025-04-01 | 2026-03-31 | 365 | 2025-26 |

The year boundaries and the labels "2024-25" and "2025-26" come from the annual reports. The label "2023-24" is inferred: the research note found it next to those dates, not in one sentence with them. The quarters, in the transition and in the other years, and the `week` block are **illustrative**: the reports print no quarter or week dates. The day counts are calendar arithmetic.

## Canonical form and `calendar_id`

After parsing, the definition is serialised with `$schema` removed, defaults written out, keys sorted by UTF-8 bytes and no insignificant whitespace. `calendar_id` is the first 16 lower-case hexadecimal characters of the SHA-256 of that text, so two definitions that differ only in key order, whitespace or written-out defaults share an id ([ADR-0008](ADR-0008-canonical-json-and-calendar-id)).

## Validation error codes

All codes below are built in 0.1.0 unless the table says otherwise, and listed in the [error catalogue](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error-catalogue). Validation reports every error it finds, sorted by `path` and then `code`. Each code has at least one error vector in [`conformance/vectors/errors/`](https://github.com/Karthik-beta/fiscalclock/tree/main/conformance/vectors/errors).

| Code | Raised when |
| --- | --- |
| `INVALID_JSON` | Not JSON, not an object, or a repeated key. |
| `UNKNOWN_FIELD` | A field the format does not define. |
| `MISSING_FIELD` | A required field is absent. |
| `INVALID_TYPE` | A field has the wrong JSON type. |
| `INVALID_VALUE` | A value is outside its allowed set or range. |
| `UNSUPPORTED_SPEC_VERSION` | `spec_version` is not 1. |
| `UNSUPPORTED_FEATURE` | A reserved part of the format is used; from 0.3.0 the hint says no release is scheduled for it. |
| `UNSUPPORTED_COMBINATION` | A subdivision type or field is not valid inside the year type or a transition. |
| `WEEKS_SUM_MISMATCH` | `periods` does not sum to 52. |
| `QUARTERS_SUM_MISMATCH` | `quarters` does not sum to the number of periods. |
| `EXTRA_WEEK_MISSING` | A week-based year has no `extra_week`. |
| `EXTRA_WEEK_OUT_OF_RANGE` | `extra_week.period` names a period the year does not have. |
| `SHORT_MONTH_POLICY_MISSING` | `start.day` is 29 to 31 and `short_month` is absent. |
| `SUBDIVISION_YEAR_MISMATCH` | `month_start_day` differs from `year.start.day`. |
| `DEFAULT_SCHEME_MISSING` | `naming.default` is not a scheme name. |
| `INVALID_TEMPLATE` | A template lacks a year or index placeholder, or has an unknown or misplaced placeholder or unbalanced braces. |
| `CENTURY_PIVOT_MISSING` | A two-digit year template has no `century_pivot`. |
| `YEAR_NUMBER_COLLISION` | A scheme gives two fiscal years the same number, or skips one. From 0.2, a skip at a change of rule is allowed, and a number that does not increase across a change is this error ([ADR-0032](ADR-0032-year-rule-history-and-transitions)). |
| `MAJORITY_TIE` | A `majority` scheme meets a year in which no calendar year holds more than half of the days, such as one split evenly between two calendar years. |
| `EXCEPTIONS_OVERLAP`, `CHANGE_NOT_ON_BOUNDARY` | From 0.2.0: a history entry's change point is out of order or not on a fiscal-year boundary (see [Timeline and change checks](#timeline-and-change-checks)). |
| `TABLE_NOT_INCREASING` | From 0.3.0: table boundaries are not strictly increasing. |
| `STUB_WITHOUT_FIXED_YEAR` | From 0.3.0: `stub` inside a week-based year. |
| `STUB_OUT_OF_BOUNDS` | From 0.3.0: a stub period is empty or off its listed length by seven days or more. |
| `RULE_CONFLICT` | From 0.3.0: an anchored subdivision does not end on the year's last day, or leaves a period empty. |

The research proposal also lists `TEMPLATES_AMBIGUOUS`, which fiscalclock does not add ([ADR-0037](ADR-0037-eras-and-templates-ambiguous)); the other codes it lists exist as of 0.3.0. The proposal's `TEMPLATE_LEVEL_MISSING` is covered in 0.1.0 by `UNKNOWN_FIELD` for an unknown template level. The proposal says older spec versions are upgraded by an `upgrade()` function; as of 0.3.0 there is only spec version 1 and no `upgrade()`.

## Reserved features

As of 0.3.0, these are rejected with `UNSUPPORTED_FEATURE`, at the prefixed path inside a history entry or transition. `anchored`, `stub` in a `week_pattern` subdivision, `special_periods`, `eras` and `exceptions.history` were reserved earlier and are now built.

| Field or value | Planned release |
| --- | --- |
| `subdivision.stub` in a `calendar_months` or `table` subdivision, or in a transition | Not scheduled ([ADR-0024](ADR-0024-stub-semantics)) |
| `extra_week.standalone`, `extra_week.by_year` | Not scheduled ([ADR-0035](ADR-0035-extra-week-standalone-and-by-year)) |
| `week.numbering: "first_full"` | Not scheduled ([ADR-0036](ADR-0036-first-full-week-numbering-deferred)) |
| `exceptions.overrides` | Not scheduled ([ADR-0038](ADR-0038-exceptions-overrides-deferred)) |

## Worked definitions

Each definition below is an example, not a built-in. The first three are checked by conformance vectors whose expected values come from independent sources; the fourth is checked by an independent generator.

### NRF 4-5-4

The year ends on the Saturday nearest 31 January, weeks start on Sunday, and years are named by the calendar year in which they start ([NRF](https://nrf.com/resources/4-5-4-calendar)). Fiscal 2023 runs from 29 Jan 2023 to 3 Feb 2024 with 53 weeks (check C04), and the 53-week years from 2016 to 2030 are 2017, 2023 and 2028 (check C03). The vector is [`nrf-4-5-4.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/oracle/nrf-4-5-4.json).

```json
{
  "spec_version": 1,
  "year": { "type": "week_based", "anchor": { "edge": "end", "month": 1, "day": "last", "rule": "nearest" } },
  "week": { "starts_on": "sunday", "numbering": "contains_start" },
  "subdivision": {
    "type": "week_pattern",
    "periods": [4, 5, 4, 4, 5, 4, 4, 5, 4, 4, 5, 4],
    "quarters": [3, 3, 3, 3],
    "extra_week": { "period": 12 }
  },
  "naming": {
    "default": "nrf",
    "schemes": { "nrf": { "year_number": "start", "templates": { "year": "FY{yyyy}", "quarter": "FY{yyyy} Q{q}" } } }
  }
}
```

### Apple-style: last Saturday of September

Apple's Form 10-Q states that its fiscal year "ends on the last Saturday of September" ([10-Q](https://www.sec.gov/Archives/edgar/data/320193/000032019324000006/aapl-20231230.htm); quote recorded in the cited vector [`apple-10q-2023-12-30.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/cited/apple-10q-2023-12-30.json)). The 53-week years from 2016 to 2030 are 2017, 2023 and 2028 (check C09). The period pattern and the extra week in period 1 are **illustrative**: the filing says the first quarter of 2023 had 14 weeks, but it does not state Apple's period pattern.

```json
{
  "spec_version": 1,
  "year": { "type": "week_based", "anchor": { "edge": "end", "month": 9, "day": "last", "rule": "last" } },
  "week": { "starts_on": "sunday", "numbering": "contains_start" },
  "subdivision": {
    "type": "week_pattern",
    "periods": [4, 4, 5, 4, 4, 5, 4, 4, 5, 4, 4, 5],
    "quarters": [3, 3, 3, 3],
    "extra_week": { "period": 1 }
  },
  "naming": {
    "default": "fy",
    "schemes": { "fy": { "year_number": "end", "century_pivot": 2069, "templates": { "year": "FY{yy}", "quarter": "Q{q} FY{yy}" } } }
  }
}
```

### ISO 8601 week-numbering year

The ISO week year starts on the Monday nearest 1 January. Check C15 confirms that this rule matches Python's `date.isocalendar()` for every year from 1600 to 2399. It must use `year_number: "majority"`: under `start` or `end`, two consecutive years get the same number, which validation rejects with `YEAR_NUMBER_COLLISION` (error vectors [`definition-year-number-collision-iso-start.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/errors/definition-year-number-collision-iso-start.json) and [`definition-year-number-collision-iso-end.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/errors/definition-year-number-collision-iso-end.json)). ISO 8601 has no periods or quarters, but `subdivision` is required, so the thirteen 4-week periods below are an arbitrary choice. The vector is [`iso-week-year.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/oracle/iso-week-year.json).

```json
{
  "spec_version": 1,
  "year": { "type": "week_based", "anchor": { "edge": "start", "month": 1, "day": 1, "rule": "nearest" } },
  "week": { "starts_on": "monday", "numbering": "contains_start" },
  "subdivision": {
    "type": "week_pattern",
    "periods": [4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4],
    "quarters": [3, 3, 3, 4],
    "extra_week": { "period": 13 }
  },
  "naming": {
    "default": "iso",
    "schemes": { "iso": { "year_number": "majority", "templates": { "year": "{yyyy}", "week": "{yyyy}-W{ww}" } } }
  }
}
```

### Fixed 1 April year

A year that starts on 1 April and is named by its start year, as in "FY 2025-26". The vector [`fixed-apr-1-india.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/vectors/oracle/fixed-apr-1-india.json) checks this shape against the independent generator. The second scheme follows the research proposal's model of the Indian assessment year as a second label for the same dates. That model is under review: the Income-tax Act, 2025 replaced "assessment year" with "tax year" from 1 April 2026, as recorded on the [Evidence](Evidence) page. Treat the `ay` scheme as **illustrative** of two schemes, not as a statement of Indian tax law.

```json
{
  "spec_version": 1,
  "year": { "type": "fixed_date", "start": { "month": 4, "day": 1 } },
  "week": { "starts_on": "monday", "numbering": "contains_start" },
  "subdivision": { "type": "calendar_months", "month_start_day": 1, "quarters": [3, 3, 3, 3] },
  "naming": {
    "default": "fy",
    "schemes": {
      "fy": { "year_number": "start", "templates": { "year": "FY {yyyy}-{yy_next}", "quarter": "Q{q} FY {yyyy}-{yy_next}" } },
      "ay": { "year_number": "start", "offset": 1, "templates": { "year": "AY {yyyy}-{yy_next}" } }
    }
  }
}
```

### Examples from the proposal that 0.1.0 could not express

- **Vishay** (a 31 December year with 13-week quarters) needs `stub`, built in 0.3.0. The proposal's Q1 anchor, the Saturday nearest 31 March, is **illustrative**: the filing does not name it. Vishay's reported Q1 ends of 1 Apr 2023 and 30 Mar 2024 are consistent with it (recorded on the [Evidence](Evidence) page), but the definition has not been checked against every reported quarter end.
- **Nepal** needs `table` years, built in 0.3.0. The boundary dates in the proposal are **illustrative**, and the proposal itself says to fill them from an official Bikram Sambat converter. The source for "16, 17 or 18 July" is a user forum comment and is unverified.
- **The broadcast calendar** needs the `anchored` subdivision, built in 0.3.0. Its month and quarter lengths are reproduced by checks C10 to C14.

## Contradictions in the source documents and how spec version 1 resolved them

The research proposal and the gap analysis contradict each other, or themselves, in several places. This wiki numbers them D1 to D12, and the [PDR](PDR) records the status of each. Those that touch the format are below.

| # | Contradiction | Resolution in spec version 1 |
| --- | --- | --- |
| D1 | `stub` is `first_and_last` in the block table but `{ "anchor": {...} }` in the Vishay example. | Resolved by [ADR-0024](ADR-0024-stub-semantics) (Accepted, 1 Nov 2026): `stub` has a required `anchor` and `absorb: "first_and_last"`. Built in 0.3.0. |
| D2 | The Nepal example uses `year_number: "table"` and `boundaries[].number`, which the block table does not define. | Resolved by [ADR-0022](ADR-0022-table-years-with-period-boundaries) (Accepted, 1 Nov 2026): `boundaries` is a list of dates and `year_number: "table"` is dropped; numbers come from `naming` and `offset`. Built in 0.3.0. |
| D3 | The anchor has no weekday field, and the proposal never says which weekday the year ends on. | Resolved: the weekday derives from `week.starts_on` ([ADR-0028](ADR-0028-anchor-weekday-from-week-start)). |
| D4 | What a `week_pattern` sums to inside a fixed-date year is unspecified. | Resolved: that combination needs `stub`, and its periods still sum to 52 weeks, with the first and last periods absorbing the partial weeks (0.3.0). Without `stub` it is `MISSING_FIELD`. |
| D9 | The gap analysis says `is_long`; the proposal says `has_extra_week`. | `has_extra_week` is the output name (see [Glossary](Glossary)). |
| D12 | Whether `anchored` and `special_periods` are in v0.1 is unclear. | Neither is in 0.1.0; both are built in 0.3.0. |

Spec version 1 also narrows the proposal in two places. The proposal allows `anchor.day` 1 to 31; the spec allows 1 to 28 or `"last"`, because days 29 to 31 do not exist in every month. The proposal says any subdivision works inside any year type; `calendar_months` needs a fixed-date year, and `week_pattern` needs a week-based year or, from 0.3.0, a fixed-date year with `stub`.
