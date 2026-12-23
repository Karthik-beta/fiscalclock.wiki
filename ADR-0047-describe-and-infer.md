# ADR-0047: `describe` and `infer`

`describe` states a whole definition in one paragraph of English. `infer` takes known year ends and quarter ends and returns every definition from a stated, bounded set that gives all of them, marks the fields that the dates cannot decide, and says where the candidates first differ.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation)** on 23 Dec 2026: the maintainer delegated the 0.5 decisions. It decides the two operations that [ADR-0039](ADR-0039-interoperability-release-and-quality-track) and [ADR-0046](ADR-0046-scope-of-0-5) put in 0.5, and had no Design decisions discussion.

## Context

- An agent that helps a user set up a calendar needs two things: a way to propose a definition from dates the user knows, and a way to show the user what a definition says ([Agents-and-MCP](Agents-and-MCP#the-planned-agent-contract-05)).
- Gate F asks that `infer` returns the correct definition first, or tied for first with every definition the dates cannot tell apart, for each cited definition whose shape it covers ([ADR-0046](ADR-0046-scope-of-0-5#decision)).
- Naming, the placement of the extra week and other organisation-specific choices never get a silent default (design rule 10 in [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)). Year ends and quarter ends say nothing about names, and only the quarter ends of a 53-week year say anything about the extra week.
- No input may make a call run or allocate without bound ([ASSURANCE.md](https://github.com/Karthik-beta/fiscalclock/blob/main/ASSURANCE.md)).
- `explain` already returns English whose wording is not part of the API.

## Decision drivers

- Nothing the dates do not show is presented as a finding.
- The set of definitions tried is stated exactly, so that "no candidates" has a precise meaning.
- The work and the output are bounded for every input.
- The year boundaries come from the code that computes them for every other operation.

## Considered options

### The result of `describe`

**Option A: structured facts,** one key per rule.

- Pro: a program can read them.
- Con: the definition already is that structure.

**Option B (chosen): one paragraph, with the `calendar_id`.**

- Pro: it can be shown to a person as it is, and the identifier says which definition was confirmed.
- Con: programs must not parse it, and tests can only check that it names the right facts.

**Option C: B with the boundaries of a range of years.**

- Pro: the planned MCP tool shows both.
- Con: `years` already returns the boundaries, so the tool can call both.

### How undecided fields are reported

**Option D: leave them out of the candidate definition.**

- Pro: an undecided field cannot be used by accident.
- Con: the candidate is not a valid definition, so it cannot be passed to `describe`, `years` or `validate`, which is how a user would check it.

**Option E: one candidate for every possible value.**

- Pro: nothing is picked.
- Con: names have no finite list of values, and the extra week alone multiplies the candidates by 12 or 13.

**Option F (chosen): a complete definition, with the paths of its placeholder values in `undetermined`,** and a candidate of its own for each choice that year or quarter ends can decide.

- Pro: every candidate can be validated and described, and nothing undecided goes unreported.
- Con: a caller that ignores `undetermined` uses placeholders.

### Input

**Option G: any of year ends, quarter ends and example labels.**

- Pro: it accepts whatever the user has.
- Con: quarter ends alone do not show which quarter ends the year, so they fit several times as many definitions. Reading a label means inferring a template, a scheme and a year number together, which is a different problem.

**Option H (chosen): at least one year end, and optionally quarter ends.**

- Pro: one year end fixes the start day of a fixed-date year and the weekday of a week-based one, so at most 25 year rules need checking.
- Con: labels cannot be used yet, so `naming` is always undetermined.

### Where candidates differ

**Option I: the first differing date of every pair.**

- Con: the output grows with the square of the number of candidates.

**Option J (chosen): the first date on which each candidate differs from the first one.**

- Pro: linear, and each date is a question to put to the user. Another call with the answer narrows the list.
- Con: two later candidates that differ from the first on the same date are told apart only by another call.

## Decision

Options B, F, H and J. [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md) is normative.

**`describe`** is an operation on a calendar, without arguments, for every definition shape. It returns `{"calendar_id","description"}`. It covers each regime and transition of `exceptions.history`, the week rule and every naming scheme with example labels. The wording may change in any release.

**`infer`** is a function without a calendar: `json::infer(args)` in Rust, `infer` and `infer_json` in Python, `infer` and `inferJson` in JavaScript, and `fiscalclock infer` on the command line. `year_ends` holds 1 to 400 last days of fiscal years, and `quarter_ends` up to 400 last days of quarters.

The covered set:

| Part | Covered |
| --- | --- |
| Fixed-date years | A start on day 1 to 28 of any month |
| Week-based years | The last given weekday of any month, or the given weekday nearest a month's last day, for all seven weekdays |
| Subdivisions of a fixed-date year | Twelve calendar months in four quarters of three |
| Subdivisions of a week-based year | 4-4-5, 4-5-4 and 5-4-4 weeks; thirteen periods of four weeks with the four-period quarter in any position; the extra week in any quarter |

Not covered: tables, `exceptions`, anchored subdivisions, stub years, special periods, start days 29 to 31, and week-based anchors on other days. Start days 29 to 31 are left out because, with `short_month` `"next"`, several of them give the same year ends as a start on the 1st of the following month, so common calendars would gain meaningless ties.

A year anchored at its start needs no candidates of its own: a year that starts on the weekday nearest the 1st of a month ends on the weekday before it nearest the previous month's last day.

**Ranking.** Only definitions that give every date are returned, so the dates do not rank one above another: all candidates are tied, in the sense of Gate F. The order is a fixed convention that the spec states, and there is no score or rank in the output.

**Bounds.** At most 25 year rules are checked and at most 57 candidates returned (one fixed-date definition, and two week-based rules with seven subdivisions and four quarters for the extra week). A list with more than 400 dates is `INVALID_ARGUMENT`. No limit on candidates is needed beyond that, and there are no new error codes. An empty list of candidates is a result, not an error.

## Consequences

Good:

- An agent can go from two or three dates in a filing to a definition, and show the user what it says and what is still open.
- The search reuses the timeline that every operation uses, so a candidate's dates and the calendar's dates cannot differ.

Bad:

- A company with an uncovered rule gets no candidates, or, with few dates, only wrong ones. The caller has to confirm the result with `describe`.
- Widening the covered set later adds candidates to the results of existing calls, so it is a change of an operation's result and needs an ADR.
- Every binding, and the C ABI, has one more function beside `validate` and `call`.

Gate F item 2 is checked by `crates/core/tests/infer.rs`. It takes the year and quarter ends that each vector in `conformance/vectors/cited/` reports, and leaves out these seven:

| Vector | Reason |
| --- | --- |
| `care-com-10q-rule-conflict` | An anchored subdivision, and the definition is invalid |
| `linde-india-annual-report-2022-23-transition`, `pghh-annual-report-2024-25-transition`, `pghh-annual-report-2025-26-transition`, `siemens-india-annual-report-2024-26-transition` | `exceptions.history` |
| `vishay-10q-quarter-ends` | A stub year |
| `nrf-53-week-years` | The source gives each year's number of weeks, not its end date |

## Links

- [Agents-and-MCP](Agents-and-MCP), [Roadmap](Roadmap#phase-5-v05)
- Related: [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0043](ADR-0043-range-operations), [ADR-0045](ADR-0045-limits-on-label-text), [ADR-0046](ADR-0046-scope-of-0-5)
