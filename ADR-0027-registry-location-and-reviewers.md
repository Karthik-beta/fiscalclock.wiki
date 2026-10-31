# ADR-0027: Definition registry location and reviewers

This open decision asks where the registry of cited real-world calendar definitions lives and who reviews its entries.

Last reviewed: 31 Oct 2026

## Status

**Proposed** on 31 Oct 2026. Open in the research proposal ("Where the definition registry lives and who reviews entries") and not decided by the maintainer. A thread in the Design decisions category of Discussions will be opened once the maintainer creates the Discussions categories. **Not built**; the registry is planned for 0.4 on the [Roadmap](Roadmap).

## Context

[ADR-0004](ADR-0004-calendar-as-data-no-presets) keeps presets out of every package API and puts real-world definitions in a separate registry. The proposal and gap analysis describe each entry: it quotes the filing sentence it encodes and is tested against that filer's reported period ends. The registry is versioned separately from the core. The proposal's risk table rates "registry entries go stale or are wrong" as Medium likelihood.

The proposal also says to use each filing's own period start and end dates as inputs, not SEC EDGAR frames, because frames align facts to calendar periods within about 30 days and can mix reporting periods. The SEC quote behind this matched in an excerpt check but is not raw-verified ([Evidence](Evidence)).

Gate E on the [Roadmap](Roadmap) requires `infer` to rank the correct definition first for every registry entry, so the registry also becomes test data.

## Decision drivers

- Entries must be checkable against cited filings by someone other than the author.
- Corrections must not need a library release.
- The core must stay free of presets.
- The project has one maintainer today, so review capacity is limited.

## Considered options

### Location

- **A separate repository under the maintainer's account.** Pros: own issues, releases and versioning; matches "kept outside the API". Cons: one more repository to maintain; cross-repository CI to run the entries against the library.
- **A directory in this repository.** Pros: one place for issues and CI; entries tested on every library change. Cons: entries share the library's version history, and it blurs the rule that example definitions live only in `docs/`, `conformance/` and the registry.
- **A GitHub organisation holding both repositories.** Pros: room for more maintainers and per-repository permissions. Cons: moving the main repository changes its URL, which every link would need to follow.

### Reviewers

- **The maintainer alone.** Pros: simple. Cons: a bottleneck, and no second check on a misread filing.
- **Two approvals, one of them a domain reviewer.** Pros: an independent check of each citation. Cons: needs reviewers who do not exist yet.
- **Automated checks plus one human approval.** Pros: CI checks each entry against its cited period-end dates, so the human reviews the citation, not the arithmetic. Cons: needs the period-end dates entered as data, which is itself error-prone.

## Decision

None yet. This ADR is **Proposed**; it must be decided before the registry work starts for 0.4.

## Consequences

Whichever option is chosen:

- Registry entries need a format for the citation and the reported period ends, which the [Agents-and-MCP](Agents-and-MCP) page will describe.
- [CONTRIBUTING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/CONTRIBUTING.md) and [GOVERNANCE.md](https://github.com/Karthik-beta/fiscalclock/blob/main/GOVERNANCE.md) need a section on registry review.

## Links

- [Agents-and-MCP](Agents-and-MCP), [Roadmap](Roadmap), [Risks](Risks), [Evidence](Evidence)
- Related: [ADR-0004](ADR-0004-calendar-as-data-no-presets), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)
