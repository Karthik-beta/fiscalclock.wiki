# ADR-0022: Whether table years accept period boundaries

Period boundaries that follow no rule go in a separate `table` subdivision keyed by date, a `table` year lists only year start dates, and year numbers come from the naming block, not from the table.

Last reviewed: 26 Nov 2026

## Status

**Accepted** on 1 Nov 2026 under the maintainer's delegation; may be revisited. The research proposal left this open ("Decisions to make before v0.1"), and the maintainer asked for the open Phase 0 decisions to be completed without them ([issue #10](https://github.com/Karthik-beta/fiscalclock/issues/10)). **Not built**: `table` years are reserved for 0.2 and rejected with `UNSUPPORTED_FEATURE` in 0.1.0 ([ADR-0021](ADR-0021-exceptions-and-table-years-release)). This decision is implemented in 0.2.

**Release moved by [ADR-0031](ADR-0031-themed-releases)** (Accepted, 15 Nov 2026): table years, the `table` subdivision and the change of `year_number: "table"` to `INVALID_VALUE` are implemented in 0.3, not 0.2. The decision is unchanged; where this page says 0.2, read 0.3.

**Built** on `main` for 0.3.0 in [pull request 96](https://github.com/Karthik-beta/fiscalclock/pull/96) ([issue #85](https://github.com/Karthik-beta/fiscalclock/issues/85)). The final code names: `TABLE_NOT_INCREASING` for a list that is not strictly increasing, and the widened `SUBDIVISION_YEAR_MISMATCH` and `QUARTERS_SUM_MISMATCH`. `week_pattern` and `calendar_months` inside a `table` year are `UNSUPPORTED_COMBINATION`. The normative text is in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#type-table); where this page and the spec disagree, the spec wins.

## Context

A `table` year lists explicit start dates, one per year, for calendars whose year boundaries follow no Gregorian rule. The proposal's example is Nepal, whose year starts on Shrawan 1. The proposal says this falls on 16, 17 or 18 July, citing a user comment on the Akaunting forum; that source is a forum comment, so the fact is **unverified** ([Evidence](Evidence)). The example's dates are **illustrative**.

The proposal itself raises the question: Nepali months follow the Bikram Sambat calendar, which `calendar_months` cannot express, so a full Nepali calendar needs period boundaries in the table too. It concludes that the `table` type "should" accept optional period boundaries, but lists the question as undecided. The gap analysis adds a second use: SAP fiscal year variants and Oracle-style period tables "arrive as lists of period start and end dates", and it proposes a `table` year type plus an importer for those lists.

**Contradiction D2.** The Nepal example uses `boundaries: [{start, number}]` and `year_number: "table"`, while the block table says `boundaries` is `[date, …]` and `year_number` is `start`, `end` or `majority`. This ADR decides the shape of `boundaries`, and with it whether a table entry can carry its own year number. The decision below resolves D2.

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

Option 3, keyed by date. The decision has three parts.

**1. `year.type: "table"` lists dates only.** `boundaries` is a strictly increasing list of ISO dates, as the proposal's block table says. Each entry is the first day of a fiscal year, and the last entry is the `end_exclusive` of the last listed year. The calendar is defined only between the first and last entry; any other date returns `OUT_OF_RANGE`. Entries carry no `number`.

**2. A new `subdivision.type: "table"` lists period start dates.** Its fields are `boundaries`, a strictly increasing list of ISO dates, each the first day of a period, and `quarters`, the number of periods in each quarter, as in the other subdivision types. It is valid inside any year type. Validation checks, over the whole supported range:

- every fiscal year boundary that the `year` block produces between the first and last entry appears in the list, so periods nest inside years;
- the first and last entries are fiscal year boundaries;
- every fiscal year between them has exactly as many periods as `quarters` sums to.

The calendar is then defined only on the fiscal years that the list covers. This narrowing of the defined range is a cross-block dependency, and the 0.2 spec must state it, as AGENTS.md design rule 2 requires. It changes no field's meaning: the year block still sets the year boundaries, and the subdivision block only has to tile them.

**3. Year numbers come from `naming`, not from the table (D2).** `boundaries[].number` and `year_number: "table"` are dropped from the design. A table year is numbered with `year_number: "start"`, `"end"` or `"majority"` and an `offset`, like any other year, and [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)'s uniqueness checks apply unchanged. The proposal's illustrative Nepal entries (2024-07-16 numbered 2081, 2025-07-17 numbered 2082, 2026-07-17 numbered 2083) are reproduced by `year_number: "start"` with `offset: 57`; that is arithmetic on illustrative data. Whether one constant offset matches Nepal's official year numbers over a long range is **unverified**, and the cited Nepal entry must check it.

What decided it:

- **ADR-0005 rules out Option 2.** Period data inside the `year` block would make one block carry another block's meaning. Option 3 puts each fact in its own block, and the only dependency is the tiling check that every subdivision type already needs. The gap analysis asks for exactly that check: "validation checks that the periods tile whatever year was produced".
- **Option 1 does not meet the stated need.** The proposal says a full Nepali calendar needs period boundaries, and the gap analysis says ERP period tables arrive as lists of period dates.
- **Keying by date removes Option 3's main con.** A list of dates does not refer to year numbers or year indexes, so it works with a `fixed_date` year (an ERP import with Gregorian years and irregular periods) as well as with a `table` year.
- **Numbers in the table add a second source of truth.** Table years are consecutive and ADR-0029 already requires consecutive, unique numbers, so a listed number can only agree with a computed one or contradict it. Keeping numbering in `naming` also keeps ADR-0005 intact. This last point is a judgement, not evidence: no real calendar in the research needs numbers that a rule plus an offset cannot produce, and if one is found it needs a new ADR, which would put an explicit number table in `naming`, not in `year`.

This ADR deliberately departs from the proposal's wording in one respect. The proposal puts optional period boundaries in "the `table` type"; this decision meets the same need with a subdivision type, for the ADR-0005 reason above.

## Consequences

Good:

- Nepali months and ERP period tables can be written without a rule, once 0.2 ships.
- D2 is resolved. The `year` block keeps the shape in the proposal's block table, and numbering stays in one place.
- Validation reuses existing ideas: strictly increasing lists and tiling.

Bad:

- A Nepali calendar needs two lists, one of year starts and one of period starts, and the year starts appear in both. Validation catches any disagreement, but the definition is longer.
- A subdivision table narrows the defined range, so a rule-based year with a table subdivision is defined only where periods are listed.

What 0.2 must implement:

- `year.type: "table"` with `boundaries: [date, …]`, and `subdivision.type: "table"` with `boundaries` and `quarters`, with the checks above.
- The validation codes, added to the catalogue in [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md) in the same pull request. The proposal's `TABLE_NOT_INCREASING` covers a list that is not strictly increasing. A year boundary missing from the subdivision list fits the existing `SUBDIVISION_YEAR_MISMATCH`, and a wrong number of periods fits `QUARTERS_SUM_MISMATCH`; the catalogue descriptions of both must be widened. The final code names are fixed in that spec change.
- Removal of `year_number: "table"` from the reserved list in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#reserved-for-later-releases). Until 0.2 it stays rejected with `UNSUPPORTED_FEATURE`. In 0.2 it becomes `INVALID_VALUE`, because it is no longer a planned value.
- Conformance vectors whose expected boundaries come from the listed dates themselves and from a cited source, never from running fiscalclock. The property tests check tiling and agreement with the listed boundaries; the 364/371-day and 400-year properties do not apply ([Testing-Strategy](Testing-Strategy)).

Not decided here:

- Period labels or month names (for example Nepali month names) in templates.
- Whether `week_pattern` or `stub` may sit inside a `table` year.
- An importer for ERP period lists, which the gap analysis proposes; it would sit outside the core.
- The official dates for Nepal or Iran. Any cited definition must take them from a primary source.

## Links

- [Definition-Format](Definition-Format), [Roadmap](Roadmap), [Evidence](Evidence), [PDR](PDR)
- [`spec/definition-v1.md`, Reserved for later releases](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#reserved-for-later-releases)
- [Issue #10](https://github.com/Karthik-beta/fiscalclock/issues/10)
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)

<!-- cspell:ignore Shrawan Akaunting -->
