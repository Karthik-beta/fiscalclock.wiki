# ADR-0035: `extra_week.standalone` and `extra_week.by_year` are deferred

The two reserved placements for the 53rd week stay reserved and are not scheduled for any release, because no filing found so far uses either. `extra_week.period` already covers every calendar the research cites.

Last reviewed: 21 Nov 2026

## Status

**Accepted** on 21 Nov 2026 by the maintainer, proposed in [issue #83](https://github.com/Karthik-beta/fiscalclock/issues/83). [Issue #88](https://github.com/Karthik-beta/fiscalclock/issues/88), which planned them, is closed as not planned. The discussion is on issue #83, because the Design decisions category of Discussions does not exist yet.

## Context

FR-010 on the [PDR](PDR) asks for `extra_week.standalone` and `extra_week.by_year`. Neither has a defined meaning: `standalone` could make the 53rd week a period of its own or leave it outside every period, and `by_year` could map each 53-week year to a period. Today a week-based year names one period that takes the extra week in every 53-week year (`extra_week.period`).

On 21 Nov 2026 a search looked for filings that place the 53rd week either way. The quotes below were checked through a summarising web fetch, not a character comparison:

| Source | Placement |
| --- | --- |
| Apple, Form 10-K for fiscal 2023 ([sec.gov](https://www.sec.gov/Archives/edgar/data/320193/000032019323000106/aapl-20230930.htm)): "An additional week is included in the first fiscal quarter every five or six years" | Always the first quarter: `extra_week.period` |
| Costco, Form 10-K for fiscal 2017 ([sec.gov](https://www.sec.gov/Archives/edgar/data/0000909832/000090983217000014/cost10k90317.htm)): "five weeks in the thirteenth period in a 53-week year" | Always period 13: `extra_week.period` |
| Kroger, fourth-quarter 2023 results ([Kroger investor relations](https://ir.kroger.com/news/news-details/2024/Kroger-Reports-Fourth-Quarter-and-Full-Year-2023-Results-Announces-Guidance-for-2024/default.aspx)): fourth-quarter sales "including $2.7 billion from the 53rd week" | The fourth quarter, in the one year checked |
| NRF ([4-5-4 calendar](https://nrf.com/resources/4-5-4-calendar)): "it is sometimes necessary to add a 53rd week to the end of the calendar for sales reporting purposes only" | The end of the year |

No source was found in which the 53rd week is a period of its own, sits outside every period, or moves between periods from one 53-week year to another. A retailer that discloses the 53rd week's sales separately still reports it inside a quarter.

## Decision drivers

- Every behaviour is backed by cited evidence (AGENTS.md, evidence rules).
- A design made without a real calendar risks a shape that the first real calendar does not fit.

## Considered options

### Option 1: Design both now from the PDR's names

Pros:

- FR-010 would be met in 0.3.

Cons:

- Each meaning would be a guess, and once released it cannot change without breaking definitions.

### Option 2: Defer both, unscheduled, until a cited calendar needs one (chosen)

Pros:

- No guessed semantics. The names stay reserved, so a later design adds behaviour without changing any accepted definition.

Cons:

- FR-010 is not met in 0.3.

## Decision

Option 2. `extra_week.standalone` and `extra_week.by_year` stay reserved and rejected with `UNSUPPORTED_FEATURE`. Their hint says they are not scheduled, instead of naming 0.3. A new ADR designs either one when someone brings a filing or published calendar that needs it.

Gate D no longer lists Costco and Kroger. Their cited vectors were added in 0.2.0 using 0.1 features only (`costco-annual-report-2017.json`, `kroger-annual-report-2018.json`), and no 0.3 feature applies to them; Gate D's third item, that every earlier check still passes, keeps them tested.

## Consequences

Good:

- 0.3 is smaller, and nothing in it rests on a guessed meaning.

Bad:

- A calendar that puts the 53rd week in different periods in different years, or in a period of its own, still cannot be written.

## Links

- [PDR](PDR) FR-010; [Roadmap](Roadmap) Gate D
- Related: [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0031](ADR-0031-themed-releases)
