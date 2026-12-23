# ADR-0049: A fiscalyear compatibility module in the Python package

The Python package gains `fiscalclock.compat.fiscalyear`: the classes of the [fiscalyear](https://github.com/adamjstewart/fiscalyear) package, bound to a calendar that you make, and computed by the fiscalclock core.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation)** on 23 Dec 2026: the maintainer delegated the 0.5 decisions. It covers Gate F item 5 on the [Roadmap](Roadmap).

## Context

[ADR-0046](ADR-0046-scope-of-0-5) puts a `fiscalyear` compatibility module in 0.5. It must reproduce the examples in fiscalyear 0.4.0's documentation, with each difference listed and explained. The documentation is the [README](https://github.com/adamjstewart/fiscalyear/blob/v0.4.0/README.rst), [basic usage](https://github.com/adamjstewart/fiscalyear/blob/v0.4.0/docs/basic_usage.rst), [advanced usage](https://github.com/adamjstewart/fiscalyear/blob/v0.4.0/docs/advanced_usage.rst) and the docstrings of [`fiscalyear.py`](https://github.com/adamjstewart/fiscalyear/blob/v0.4.0/fiscalyear.py).

fiscalyear's interface conflicts with three [design rules](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#design-rules):

- its calendar is module-level variables, changed by `setup_fiscal_calendar` and the `fiscal_calendar` context manager (rule 3);
- its `start` and `end` are datetimes, and it has a `FiscalDateTime` class (rule 4);
- `today()`, `now()` and `current()` read the clock (rule 6).

Rule 1 bans names of organisations, countries, standards and calendar families. `fiscalyear` is the name of a Python package and is none of these, so the module name keeps to the rule.

## Decision drivers

- Code written for fiscalyear should need few changes.
- The design rules hold in every module of every package.
- Year and quarter boundaries come from the core, so they cannot drift from it.
- No new dependency.

## Considered options

### Option 1: A module that copies fiscalyear's interface exactly

Pros: a change of import line is enough. Cons: it breaks rules 3, 4 and 6, and two libraries in one process could change each other's calendar.

### Option 2: A factory that returns a calendar with its own classes (chosen)

Pros: keeps the class names and most members; several calendars can be used at once; follows the design rules. Cons: the setup line, and every use of a time or of the clock, must change.

### Option 3: A migration guide only

Pros: no code. Cons: it does not meet Gate F item 5.

## Decision

Option 2.

```python
from fiscalclock.compat import fiscalyear

fy = fiscalyear.calendar("previous", 10, 1)  # start_year, start_month, start_day
a = fy.FiscalYear(2017)
assert str(a.q3) == "FY2017 Q3"
assert a.start.isoformat() == "2016-10-01"
```

`calendar()` returns a `Calendar` with the classes `FiscalYear`, `FiscalQuarter`, `FiscalMonth`, `FiscalDay` and `FiscalDate`. It builds an ordinary definition: a `fixed_date` year, `calendar_months` with four quarters of three months, `short_month: "clamp"` for a start day of 29 or more, and years numbered by `start` with `offset` 1 for `"previous"` and 0 for `"same"`. The module converts values; the core finds every boundary.

## Differences from fiscalyear 0.4.0

### In the documented examples

| fiscalyear | This module | Why |
| --- | --- | --- |
| `setup_fiscal_calendar(...)` changes the calendar of every object, those already made included. | `calendar(...)` returns a new calendar. Objects already made keep theirs. | Rule 3. |
| `with fiscal_calendar(...):` | No context manager. Call `calendar(...)` and use its classes. | Rule 3. |
| The default calendar is `("previous", 10, 1)`, and omitted settings keep the current ones. | All three arguments are required. | That default is one country's calendar, and fiscalclock has no presets (rules 1 and 10). |
| `start` and `end` are `FiscalDateTime`: midnight, and 23:59:59 on the last day. | They are `FiscalDate`: the first and the last day. `end_exclusive` is added. | Rules 4 and 5. |
| `FiscalDateTime` | Not provided. Use `FiscalDate` with the date in the time zone you mean. | Rule 4. |
| `FiscalYear.current()`, the same on the other classes, `FiscalDate.today()`, `FiscalDateTime.now()` | Not provided. Pass your own date: `d = date.today()`, then `fy.FiscalDate(d.year, d.month, d.day)`. | Rule 6. |
| `FiscalDay(2017, 250).start` is documented as 6 June 2017. | 7 June 2017. | The documentation is wrong: 1 October 2016 plus 249 days is 7 June, and fiscalyear 0.4.0's code computes that. |

Every other value in the examples is the same. [`test_fiscalyear.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/tests/test_fiscalyear.py) holds them.

### Outside the documented examples

- Errors are `FiscalclockError`, which is a `ValueError`, with fiscalclock's codes and messages. A year outside the supported range of [ADR-0018](ADR-0018-supported-date-range) is an error.
- A datetime tested with `in` raises `TIMESTAMP_REJECTED`.
- With a start day past the end of a month (for example the 31st), fiscalyear's `FiscalQuarter.start` uses the month's last day, but `FiscalMonth.start` passes the day on unchanged and fails for a shorter month. Here both use the last day.
- Objects from two `calendar()` calls are never equal and cannot be ordered. Comparing, say, a year with a quarter using `==` gives `False` instead of raising `TypeError`.
- `in` compares days, so it gives `False`, not an error, for a longer period inside a shorter one.
- The classes and their objects cannot be pickled, because each calendar makes its own classes.
- A `FiscalDate` is a `datetime.date`, but `FiscalCalendar`'s methods accept only an exact `datetime.date`, so pass it `d.isoformat()`.
- The module variables (`START_YEAR`, `START_MONTH`, `START_DAY`) and constants are not provided.

## Consequences

Good: most fiscalyear code moves over by changing its setup line, and can hold several calendars.

Bad: this is a second Python interface to keep, and it is in Python only. It covers fixed-date years with calendar months; for week-based years, use `FiscalCalendar`.

## Links

- [ADR-0046](ADR-0046-scope-of-0-5), [ADR-0006](ADR-0006-civil-dates-only), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0030](ADR-0030-type-safe-public-api-in-every-package), [Roadmap](Roadmap)
