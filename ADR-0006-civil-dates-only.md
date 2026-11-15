# ADR-0006: Civil dates only

Every public function that takes a date accepts only a civil date, with no time or zone, and every binding rejects timestamps with `TIMESTAMP_REJECTED`.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: design principle 6 of the research proposal and finding 9 of the gap analysis. **Built in 0.1.0**, except the zone-aware helper that converts an instant to a date, which is not built yet.

## Context

A fiscal calendar maps a calendar day to a period, so the input must be a calendar day. The proposal and the gap analysis both describe how timestamps go wrong:

- In JavaScript, `new Date("2026-03-31")` is midnight UTC while `new Date(2026, 2, 31)` is local midnight, so the same input can land on different days in India and the US.
- In Python, `datetime` and pandas `Timestamp` are subclasses of `date`, so a timestamp passes a `date` type check and is silently truncated.

Temporal's `PlainDate` is a civil date type in JavaScript. As of 31 Oct 2026, Node.js 26 enables Temporal by default ([Node.js 26.0.0 release notes](https://nodejs.org/en/blog/release/v26.0.0)) and Safari stable does not ship it ([caniuse](https://caniuse.com/temporal)); WebKit bug 320164, cited by the proposal, is closed as a duplicate of [bug 223166](https://bugs.webkit.org/show_bug.cgi?id=223166) ([Evidence](Evidence)).

## Decision drivers

- No silent wrong answers: a wrong day is worse than an error for reporting dates.
- Inputs must be unambiguous without knowing the caller's time zone.
- Each language's natural date type should work where it is a civil date.

## Considered options

### Option 1: Accept timestamps and use their UTC date

Pros:

- Convenient; any date-like value works.

Cons:

- Gives the wrong day for callers east or west of UTC near midnight, which is the bug this rule exists to prevent.

### Option 2: Accept timestamps and use the host's local zone

Pros:

- Matches what many users expect on their own machine.

Cons:

- The same call gives different answers on different servers, which breaks determinism ([ADR-0017](ADR-0017-pure-deterministic-core)).

### Option 3: Accept only civil dates; convert instants through an explicit helper that takes an IANA zone (chosen)

Pros:

- Every input names exactly one day.
- The caller states the zone once, at the point of conversion.

Cons:

- Callers holding timestamps must convert first, which is one more step.
- Python's subclass relationship means an `isinstance` check is not enough; the binding must check the exact type.

## Decision

Option 3. [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) design rule 4 lists the accepted types:

- Rust: the core's `Date`.
- Python: an object whose `type()` is exactly `datetime.date`, or an ISO `YYYY-MM-DD` string.
- JavaScript: an ISO `YYYY-MM-DD` string or a `Temporal.PlainDate`.

Python `datetime.datetime`, pandas `Timestamp` and JS `Date` are rejected with `TIMESTAMP_REJECTED`. The npm package also rejects Temporal `PlainDateTime`, `ZonedDateTime` and `Instant` ([npm README](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/README.md)). In the core's JSON API a date is a `YYYY-MM-DD` string, and anything else, including a time or zone suffix, is `INVALID_DATE` ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md)).

Tests prove the rejection in each binding: [`bindings/python/tests/test_api.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/tests/test_api.py) and [`bindings/js/test/api.test.js`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/test/api.test.js).

## Consequences

Good:

- A date means the same day in every language and on every machine.
- Temporal is optional: ISO strings work in every JavaScript runtime, so no polyfill is required.

Bad:

- The zone-aware helper (`fromInstant(date, zone)` in the proposal) is not built in 0.1.0, so users convert timestamps with their own tools. Its release is not yet scheduled on the [Roadmap](Roadmap); this is an open question.
- Accepting chrono, jiff or time dates in Rust waits on the optional conversions planned for 0.4 ([ADR-0003](ADR-0003-own-date-type)).

## Links

- [Semantics](Semantics), [Evidence](Evidence)
- [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error-catalogue) (`INVALID_DATE`, `TIMESTAMP_REJECTED`)
- Related: [ADR-0003](ADR-0003-own-date-type), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0018](ADR-0018-supported-date-range)

<!-- cspell:ignore chrono -->
