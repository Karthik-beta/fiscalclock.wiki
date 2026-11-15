# ADR-0004: Calendar as data with no presets; registry outside the API

Every calendar is a JSON definition the user supplies, no package names a calendar in its API, and cited real-world definitions are planned for a separate registry.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: design principle 1 of the research proposal, and finding 10 of the gap analysis, which adds the separate registry. **The no-presets rule is built in 0.1.0. The registry is planned for 0.6** (0.4 until [ADR-0031](ADR-0031-themed-releases)), and [ADR-0027](ADR-0027-registry-location-and-reviewers) (Accepted, 1 Nov 2026) decides where it lives.

## Context

Real fiscal calendars combine year bounds, subdivision and naming freely. The proposal's survey of filings (Vishay, Costco, Kroger, Care.com, the broadcast calendar) shows shapes that no family-based preset covers (see [Analysis](Analysis)). Libraries that ship presets tie behaviour to a name: fiscal-year-calendar, for example, bundles country presets and connectors in one package, according to the proposal.

A preset also hides choices that differ between organisations, such as where the extra week goes and how years are numbered. The proposal's principle 5 makes those choices explicit ([ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration)).

The gap analysis pointed out the cost: with no presets, an agent asked to "use Costco's calendar" has nothing to load. Its answer is a separate, versioned data repository of definitions, each quoting the filing sentence it encodes and tested against the filer's reported period ends.

## Decision drivers

- The library must stay neutral about any country, company or standard.
- A preset's behaviour cannot change without changing what a name means to every user.
- Users and agents still need a checked starting point for well-known calendars.

## Considered options

### Option 1: Named constructors for common calendars (for example an NRF or ISO constructor)

Pros:

- Shortest path for users of those calendars.

Cons:

- The library takes on responsibility for each named calendar's correctness and its future rule changes.
- Users of unlisted calendars are second-class, and presets invite requests for more presets.

### Option 2: Data only, examples in documentation and tests (chosen, with Option 3)

Pros:

- One code path for every calendar, so every calendar gets the same validation and tests.
- Example definitions in `docs/` and `conformance/` can carry citations and an **illustrative** label where unchecked.

Cons:

- Every user writes or copies a definition, even for common calendars.

### Option 3: A separate, cited registry outside the API (chosen, with Option 2)

Pros:

- Gives agents and users a verified starting point without putting names into the API.
- Versioned separately, so a registry correction does not need a library release.

Cons:

- Another repository to maintain and review; entries can go stale (the proposal's risk table rates this Medium).

## Decision

Options 2 and 3. [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) design rule 1 states the check: no public function, constructor, constant, enum variant or module in any package is named after an organisation, country, standard or calendar family. Example definitions live only in `docs/`, `conformance/` and the separate registry.

In 0.1.0 the README's NRF definition is labelled as an example, not a built-in, and the conformance vectors hold the NRF and ISO 8601 definitions as data ([`conformance/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/README.md)).

## Consequences

Good:

- Any calendar the format can express is supported equally.
- The [Definition-Format](Definition-Format) page can show worked definitions with their evidence status instead of hiding them behind names.

Bad:

- Until the registry exists (planned for 0.6), users find definitions only in the documentation and the vectors.
- Registry entries must be reviewed against filings, which needs reviewers; [ADR-0027](ADR-0027-registry-location-and-reviewers) is still open.

## Links

- [Definition-Format](Definition-Format), [Agents-and-MCP](Agents-and-MCP), [Analysis](Analysis), [Risks](Risks)
- [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md)
- Related: [ADR-0005](ADR-0005-independent-definition-blocks), [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration), [ADR-0027](ADR-0027-registry-location-and-reviewers)
