# ADR-0052: A pandas accessor in the Python package

`import fiscalclock.pandas` registers a `fiscalclock` accessor on pandas Series. Its one method, `dimension(calendar)`, returns the `dimension` row of each date on the Series' index. pandas is an optional extra.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation) on 23 Dec 2026: the maintainer delegated the 0.5 decisions.** The [Roadmap](Roadmap#phase-6-v06) puts the accessor in 0.6.

## Context

- pandas lets a library add a namespace to every Series with `pandas.api.extensions.register_series_accessor(name)`. The accessor class's `__init__` takes the Series, and pandas asks it to raise `AttributeError` if the Series does not suit it ([pandas API reference](https://pandas.pydata.org/docs/reference/api/pandas.api.extensions.register_series_accessor.html), 3.1.2 as of 23 Dec 2026; [Extending pandas](https://pandas.pydata.org/docs/development/extending.html)).
- pandas `Timestamp` is a subclass of `datetime.date`, and design rule 4 rejects it ([ADR-0006](ADR-0006-civil-dates-only)). A pandas column of dates is usually `datetime64`, whose values are timestamps.
- No binding may hold global state or a default calendar ([ADR-0017](ADR-0017-pure-deterministic-core)).
- `dimension` accepts at most 146,097 days in one call ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#operations)).
- Public signatures use no `Any` ([ADR-0030](ADR-0030-type-safe-public-api-in-every-package)).
- The Arrow bulk path of [ADR-0012](ADR-0012-arrow-pycapsule-bulk-path) is not built.

## Decision drivers

- No new required dependency.
- No calendar arithmetic in the binding.
- No silent wrong day.

## Considered options

### How the calendar is given

- **An argument of each call (chosen).** `s.fiscalclock.dimension(cal)`. Pro: no state, and several calendars work side by side. Con: repeated on every call.
- **A registered or default calendar.** Con: global state, which ADR-0017 forbids.
- **Stored in `Series.attrs`.** Pro: travels with the data. Con: a hidden input, and pandas [documents `attrs` as experimental](https://pandas.pydata.org/docs/reference/api/pandas.Series.attrs.html).

### `datetime64` columns

- **Reject them all.** Pro: the strictest reading of rule 4. Con: the accessor would refuse the column type that pandas users have.
- **Take the date of any value.** Con: drops a time or zone silently, the error that ADR-0006 exists to prevent.
- **Accept only values with no time zone and no time of day (chosen).** Pro: each names exactly one day. Con: it is a conversion from a timestamp type, so it is stated in the docstring and the README. A column that holds real midnight instants in an unstated zone is read as the dates it shows.

### Methods

- **`dimension` only (chosen).** Pro: every fiscal value, label and period bound is one of its columns, under the names of [ADR-0042](ADR-0042-dimension-columns-for-0-4) and the spec. Con: a user who wants one column computes them all.
- **A method or property per value** (`fiscal_year`, `quarter`, `label`). Pro: shorter. Con: more API and names to keep in step, for what `[...]` already does.

## Decision

- `fiscalclock/pandas.py` is imported only on request; `import fiscalclock` imports nothing from it or from pandas. The extra is `fiscalclock[pandas]`.
- The class is public as `FiscalAccessor`, because type checkers cannot see registered accessors.
- Accepted input: `datetime64` values with no time zone and no time of day, `datetime.date` objects (exact type), and missing values. A time zone, a time of day, a `datetime` or a `Timestamp` object is `TIMESTAMP_REJECTED`. Anything else, strings included, is `INVALID_ARGUMENT`; a year outside 1 to 9999 is `OUT_OF_RANGE`. These errors are at `date`.
- Rather than raise `AttributeError` when the accessor is created, the method raises `FiscalclockError`, so the failure has a stable code (design rule 7).
- One `dimension` call runs from the earliest date to the day after the latest, and rows are matched by date. Its limits apply: dates more than 146,097 days apart are `INVALID_ARGUMENT`, and a date outside the supported fiscal years is `OUT_OF_RANGE`, at the paths `dimension` gives.
- The result has the Series' index and the columns of `dimension`, with the core's values: dates stay ISO strings. Integers are `Int64`, booleans `boolean`, text `string`. A missing date gives a row of `<NA>`.

## Consequences

Good:

- The values are the core's own, and pandas stays optional.

Bad:

- A call builds a row for every day of the range, however few dates the Series holds, so one far outlier is costly. At the 146,097-day limit this is that many rows of Python objects; time and memory are not measured.
- The extra declares `pandas>=2.2`, and CI tests only pandas 3.0.6 with Python 3.14.
- The Arrow path, when built, can replace the rows-as-dicts step without changing the accessor.

## Links

- [Roadmap](Roadmap#phase-6-v06), [ADR-Index](ADR-Index)
- Related: [ADR-0006](ADR-0006-civil-dates-only), [ADR-0012](ADR-0012-arrow-pycapsule-bulk-path), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0030](ADR-0030-type-safe-public-api-in-every-package), [ADR-0042](ADR-0042-dimension-columns-for-0-4)
