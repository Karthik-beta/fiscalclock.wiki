# ADR-0024: stub semantics for fixed-date years with week-based periods

This open decision asks how a fixed-date year with week-based periods, such as Vishay's, places its week grid and absorbs the partial weeks at each end, and what its week pattern must sum to.

Last reviewed: 31 Oct 2026

## Status

**Proposed** on 31 Oct 2026. Open in the research proposal ("Exact semantics of `stub` for fixed-date years with week-based periods, checked against Vishay's reported quarter ends") and not decided by the maintainer. A thread in the Design decisions category of Discussions will be opened once the maintainer creates the Discussions categories. **Not built**: in 0.1.0 `subdivision.stub` is rejected with `UNSUPPORTED_FEATURE`, and `week_pattern` inside a `fixed_date` year is rejected with `UNSUPPORTED_COMBINATION`.

## Context

Vishay's 10-Q describes "13-week periods beginning on a Sunday and ending on a Saturday, except for the first fiscal quarter, which always begins on January 1, and the fourth fiscal quarter, which always ends on December 31". The quote matched the filing in an excerpt check; sec.gov refused a raw fetch, so it is not raw-verified ([Evidence](Evidence)). The year is fixed (1 January to 31 December) but the quarters are built from weeks, so the first and last quarters absorb partial weeks.

The proposal's Vishay definition anchors the week grid so that Q1 ends on the Saturday nearest 31 March. The filing does not name that anchor, so the definition is **illustrative**. Vishay's reported Q1 ends, 1 Apr 2023 and 30 Mar 2024, match "Saturday nearest 31 March" ([Evidence](Evidence)); two years are not proof of the rule.

## Contradictions

- **D1 (open).** The proposal's block table documents `stub: first_and_last`, a value saying the first and last periods absorb partial weeks. Its Vishay example instead writes `stub: { "anchor": { "month": 3, "day": "last", "rule": "nearest" } }`, an object that places the week grid. The two cannot both be the format.
- **D4 (open).** `WEEKS_SUM_MISMATCH` requires a `week_pattern` to sum to 52 weeks only inside a `week_based` year. What a pattern must sum to inside a `fixed_date` year is unspecified. Vishay's `[13, 13, 13, 13]` sums to 52 weeks, but a fixed-date year has 365 or 366 days, so one or two days must go somewhere.

## Decision drivers

- Reproduce Vishay's reported quarter ends exactly.
- Express the grid anchor explicitly, not as an inferred default.
- Keep `stub` meaningful only where partial weeks exist (`STUB_WITHOUT_FIXED_YEAR` in the proposal).

## Considered options

### Option 1: `stub: "first_and_last"` only (the block table)

Pros:

- Simple to state.

Cons:

- Does not say where the week grid starts, so it cannot reproduce Vishay's Q1 end without another rule, which would be an implicit default.

### Option 2: `stub: { anchor }` (the Vishay example)

Pros:

- States the grid anchor with the same `month`, `day` and `rule` vocabulary as week-based year anchors.

Cons:

- Leaves implicit which periods absorb the partial weeks; the example assumes Q1 and Q4.

### Option 3: An object with both the anchor and which periods absorb the stub

Pros:

- Fully explicit; covers calendars that put the stub elsewhere.

Cons:

- More fields to validate; no real calendar in the research needs a non-default stub placement yet.

For D4, the options are: require the pattern to sum to 52 and let the stub periods absorb the remaining days; require it to describe only the whole-week interior periods; or drop the sum rule for fixed-date years and rely on tiling validation.

## Decision

None yet. This ADR is **Proposed**. It must be decided, and checked against Vishay's reported quarter ends over more years, before `stub` is implemented in 0.2 and before any Vishay vector moves from illustrative to cited.

## Consequences

Whichever option is chosen:

- D1 and D4 are settled together, and the [Definition-Format](Definition-Format) page and spec are updated.
- A cited Vishay conformance vector becomes possible; Gate C on the [Roadmap](Roadmap) requires one.

## Links

- [Definition-Format](Definition-Format), [Analysis](Analysis), [Evidence](Evidence), [Roadmap](Roadmap)
- [`spec/definition-v1.md`, Reserved for later releases](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#reserved-for-later-releases)
- Vishay Form 10-Q (2024): the citation and its check status are on the [Evidence](Evidence) page
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0028](ADR-0028-anchor-weekday-from-week-start)
