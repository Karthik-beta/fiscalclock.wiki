# ADR-0005: Independent definition blocks

A definition has five blocks, `year`, `week`, `subdivision`, `naming` and `exceptions`, which are parsed and validated separately, and no field in one changes the meaning of a field in another unless the spec states the dependency.

Last reviewed: 21 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: design principle 2 of the research proposal and finding 2 of the gap analysis. **Built in 0.1.0 for the four blocks it implements**; `exceptions` is reserved: `history` is built in 0.2 and `overrides` is not scheduled ([ADR-0038](ADR-0038-exceptions-overrides-deferred)) ([ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0031](ADR-0031-themed-releases)).

## Context

The gap analysis found that an earlier design tied subdivision to the year type: a week-based subdivision worked only inside a week-based year. That ruled out Vishay, whose year runs 1 January to 31 December with 13-week quarters. It also found two week concepts describing the same thing in two places. The proposal's answer is that real calendars vary on separate axes (how the year is bounded, subdivided and named), so the format should treat each axis as its own block, and "any subdivision works inside any year type".

## Decision drivers

- Cover the shapes in the research (see [Analysis](Analysis)) without a special case per shape.
- A reader should be able to understand one block without reading the others.
- Validation errors should point at one block's path.

## Considered options

### Option 1: Family-based definitions (one type per calendar family)

Pros:

- Simple for the four textbook families.

Cons:

- Cannot express Vishay, the broadcast calendar or Care.com, each of which mixes features of different families.

### Option 2: Independent blocks with explicit cross-block rules (chosen)

Pros:

- One format covers every combination the research found.
- Each block has its own section in the spec and its own error paths.

Cons:

- Some combinations need extra rules before they are meaningful (for example week-based periods inside a fixed-date year need `stub`), and those rules are not designed yet.

### Option 3: Free-form rules (a small language for boundaries)

Pros:

- Maximum expressiveness.

Cons:

- Hard to validate over the whole range, hard to explain, and hard to keep identical across languages.

## Decision

Option 2. [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) design rule 2 states the check: the five blocks are parsed and validated as separate blocks, and no field in one block changes the meaning of a field in another, except where [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md) states the dependency.

The dependencies the 0.1.0 spec states are:

- A week-based year's boundary weekday comes from `week.starts_on` ([ADR-0028](ADR-0028-anchor-weekday-from-week-start)).
- `calendar_months.month_start_day` must equal `year.start.day` (`SUBDIVISION_YEAR_MISMATCH`).
- Year numbering is validated against the year boundaries ([ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)).

Not every combination works in 0.1.0. `calendar_months` is valid only inside a `fixed_date` year, and `week_pattern` only inside a `week_based` year; other pairs are rejected with `UNSUPPORTED_COMBINATION`. Week-based periods inside a fixed-date year wait for `stub`, decided in [ADR-0024](ADR-0024-stub-semantics) (Accepted, 1 Nov 2026) and planned for 0.3.

## Consequences

Good:

- New year types and subdivisions (`table`, `anchored`) can be added in 0.3 without changing the existing blocks.
- Error paths name one block, such as `subdivision.periods`, which makes errors easier to fix.

Bad:

- The principle "any subdivision works inside any year type" is a goal, not a 0.1.0 fact. Two of the four 0.1.0 pairings are rejected.
- Each stated dependency is an exception the reader must learn.

## Links

- [Definition-Format](Definition-Format), [Analysis](Analysis)
- [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md)
- Related: [ADR-0004](ADR-0004-calendar-as-data-no-presets), [ADR-0024](ADR-0024-stub-semantics), [ADR-0028](ADR-0028-anchor-weekday-from-week-start), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)
