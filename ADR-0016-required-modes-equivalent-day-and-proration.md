# ADR-0016: Required modes for equivalent day and proration basis

`equivalent_day` takes a required named mode and `split` takes a required proration basis, with no default for either.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: design principle 5 and "Semantics in detail" in the research proposal, and finding 4 of the gap analysis. **Proration is planned for 0.4 and equivalent day for 0.5** on the [Roadmap](Roadmap) (0.2 and 0.3 until [ADR-0031](ADR-0031-themed-releases)). **Neither is built in 0.1.0.**

## Context

"The same day last year" has two common meanings in a week-based calendar, and they disagree in the year after a 53-week year. An earlier draft defined `equivalent_day` as 364 days back, the same weekday and the same fiscal week; the gap analysis showed that is false. NRF fiscal 2024 starts on 4 Feb 2024 (check C05), and 364 days earlier is 5 Feb 2023, which is week 2 of fiscal 2023, not week 1 (check C06). In the year after a 53-week year the same fiscal position is 371 days back (check C07). All three checks are in [`research/verification/`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/verification/README.md).

Proration has the same problem: splitting a contract across periods by actual days, equally per period, by weeks or by 30/360 gives different amounts, and organisations differ in which they use.

## Decision drivers

- No silent defaults for organisation-specific choices.
- Year-over-year comparisons and revenue splits must reconcile.
- Two systems built on the library must agree.

## Considered options

### Option 1: A default mode and basis, with overrides

Pros:

- Shorter calls for the common case.

Cons:

- The default is right for some organisations and silently wrong for others. Which case is "common" differs by industry.

### Option 2: Required named modes, no default (chosen)

Pros:

- Every call states its meaning, so results are reproducible from the call alone.

Cons:

- Callers must learn the modes before the first call.

### Option 3: Return every mode's answer at once

Pros:

- No choice needed at call time.

Cons:

- Pushes the choice to the caller anyway, with a larger result.

## Decision

Option 2. [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) design rule 10 lists equivalent-day mode and proration basis among the choices with no default in the spec or in any binding's function signature; omitting them is an error.

The planned modes, from the proposal:

- `equivalent_day`: `same_position` (same fiscal week and weekday; 364 days back, or 371 in the year after a 53-week year) and `same_weekday` (always 364 days back). For a date in week 53, `same_position` returns `NO_COUNTERPART`. In fixed-date years a third mode, `same_date`, returns the same month and day.
- `split` bases: `actual_days`, `equal_per_period`, `weeks` and `days_30_360`. Shares are exact rationals. `allocate` splits an amount in minor units by largest remainder, with ties to the earliest period.

Business-day bases are out of scope ([ADR-0015](ADR-0015-scope-boundaries)).

**Contradiction D6.** The gap analysis puts `equivalent_day` in v0.1; the proposal's feature table puts it in v0.3. The roadmap follows the proposal, which is the source of truth, so equivalent day was planned for 0.3, after proration; [ADR-0031](ADR-0031-themed-releases) renumbered that release 0.5 without changing the order. This is a choice between the two documents, recorded here, not a silent resolution.

## Consequences

Good:

- A comparison or split is reproducible from its arguments.

Bad:

- Neither feature is in 0.1.0, so users comparing years or prorating amounts must do it themselves for now.
- The exact rational representation in JSON is not yet specified; API version 1 output has no floating-point numbers, and the proposal's float convenience field will need a spec change.

## Links

- [Semantics](Semantics), [Roadmap](Roadmap), [PDR](PDR)
- [`research/verification/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/research/verification/README.md) (C05, C06, C07)
- Related: [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0015](ADR-0015-scope-boundaries)
