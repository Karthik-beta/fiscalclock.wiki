# ADR-0043: Range operations: overlapping periods, period-to-date and trailing periods

The core's JSON API gains three operations:

- `overlapping`: the periods at a level that overlap a date range.
- `to_date`: the period-to-date range for a date.
- `trailing`: the *n* periods at a level that end with the period containing a date.

They use the existing error codes and add none.

Last reviewed: 11 Dec 2026

## Status

**Accepted** on 11 Dec 2026 by the maintainer, as recommended in [issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174). It was proposed the same day and discussed on [issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174), because the Design decisions category of Discussions does not exist yet. [Issue #176](https://github.com/Karthik-beta/fiscalclock/issues/176) builds it. The [Roadmap](Roadmap#phase-4-v04) puts range operations in 0.4, and [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) requires an ADR for a change to the public API.

## Context

- Every period is half-open, `[start, end_exclusive)`, and no operation reads the clock. "Current" questions take the date as an argument (design rules 5 and 6; [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#conventions)).
- `shift` moves `n` steps at one level across fiscal years and skips special periods. A result outside the supported range is `OUT_OF_RANGE` at `n` ([`api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#operations)).
- `dimension` limits a range to 146,097 days, and `years` to 10,000 years, so no call returns unbounded output.
- Today a user answers "which periods touch this range", "quarter to date" and "the last 13 periods" with several `locate`, `shift` and `children` calls. The edge cases are where those recipes go wrong: a 53rd week, a stub year, a change of rule, special periods.
- Comparable periods and equivalent days (for example "the same quarter last year") are planned for 0.7 ([Roadmap](Roadmap#phase-7-v07)).
- Design rule 1 forbids names taken from an organisation, standard or calendar family.

## Decision drivers

- One call per question, with the edge cases decided once and tested with oracle vectors.
- Results are Period values or half-open ranges, as everywhere else.
- Bounded output.
- No new error codes unless an existing one cannot say what went wrong.
- Nothing that 0.7's comparisons will need to redefine.

## Considered options

### Option 1: Document recipes built from existing operations

- Pro: no new API.
- Con: every user reimplements them, in every language, including the edge cases.

### Option 2 (chosen): Three operations in the JSON API

- Pro: one definition and one set of vectors, shared by every binding (design rule 9).
- Con: three more operations to keep stable until 1.0.

### Option 3: A general range algebra (intersect, union, split by level)

- Pro: covers more questions.
- Con: much more API to freeze before anyone has asked for it, and it overlaps 0.7's comparisons. It can come later without changing these three.

## Decision

Option 2.

| Operation | Arguments | Result |
| --- | --- | --- |
| `overlapping` | `level`, `start`, `end_exclusive` (`start` ≤ `end_exclusive`, at most 146,097 days) | Array of the Periods at `level` whose `[start, end_exclusive)` shares at least one day with the range, in order. An empty range gives `[]`. Special periods hold no days, so they never overlap. |
| `to_date` | `level`, `date` | `{"period":Period,"start":"…","end_exclusive":"…","days":n}`: the Period at `level` containing `date`, and the range from its `start` to the day after `date`. |
| `trailing` | `level`, `date`, `n` (integer, 1 ≤ `n` ≤ 10,000) | Array of `n` Periods at `level`, oldest first. The last one contains `date`, and each is the `shift` by 1 of the one before, so special periods are skipped. |

Errors, all existing codes:

- A missing argument, or one of the wrong type, is `INVALID_ARGUMENT` at its name.
- An `n` outside 1 to 10,000 is `INVALID_ARGUMENT` at `n`.
- `start` after `end_exclusive`, or a range longer than 146,097 days, is `INVALID_ARGUMENT` at `end_exclusive`, as for `dimension`.
- A date outside the supported range is `OUT_OF_RANGE` at that argument.
- When `trailing` would need a period before the first supported fiscal year, it is `OUT_OF_RANGE` at `n`, as for `shift`.
- For `overlapping`, a range that reaches outside the supported range is `OUT_OF_RANGE` at the bound that does.

Bindings follow their existing naming, as `dimension_csv` and `dimensionCsv` do: `overlapping`, `to_date` and `trailing` in Python and Rust, and `overlapping`, `toDate` and `trailing` in JavaScript. Each has closed types and typecheck lines that must fail.

Properties tested in Rust, with oracle vectors from an independent generator:

- The periods `overlapping` returns are contiguous and in order. The first contains `start` and the last contains the day before `end_exclusive`.
- The range from `to_date` is a prefix of its period and ends the day after `date`.
- `trailing(level, date, n)` ends with the period that `locate(date)` gives at that level, and its last `n − 1` periods equal `trailing(level, date, n − 1)`.

## Consequences

Good:

- Three common reporting questions get one call each, the same answer in every language, and tested edge cases.

Bad:

- More operations to keep stable through 0.8's API review and to freeze at 1.0.
- `to_date` returns a new shape (a Period with a range), which the spec and both bindings' types must describe.

## Links

- [Roadmap](Roadmap#phase-4-v04), [ADR-Index](ADR-Index), issues [#174](https://github.com/Karthik-beta/fiscalclock/issues/174) and [#176](https://github.com/Karthik-beta/fiscalclock/issues/176)
- Related: [ADR-0007](ADR-0007-half-open-intervals), [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0034](ADR-0034-special-periods), [ADR-0039](ADR-0039-interoperability-release-and-quality-track)
