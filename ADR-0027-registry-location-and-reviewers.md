# ADR-0027: Definition registry location and reviewers

The registry of cited real-world definitions lives in a separate repository under the maintainer's account, and each entry merges only after automated checks against its cited period ends pass and one human reviewer approves the citation.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 1 Nov 2026 under the maintainer's delegation; may be revisited. The research proposal left this open ("Where the definition registry lives and who reviews entries"), and the maintainer asked for the open Phase 0 decisions to be completed without them ([issue #12](https://github.com/Karthik-beta/fiscalclock/issues/12)). **Not built**: no registry repository exists yet. This decision is implemented with the registry work in 0.6 on the [Roadmap](Roadmap) (0.4 until [ADR-0031](ADR-0031-themed-releases)).

## Context

[ADR-0004](ADR-0004-calendar-as-data-no-presets) keeps presets out of every package API and puts real-world definitions in a separate registry. The proposal and gap analysis describe each entry: it quotes the filing sentence it encodes and is tested against that filer's reported period ends. The registry is versioned separately from the core. The proposal's risk table rates "registry entries go stale or are wrong" as Medium likelihood.

On location, both documents already lean one way. The proposal describes a "separate, versioned data repo", and the gap analysis's checklist asks for a "cited definition registry in a separate repo". Neither says whose account or organisation holds it.

The proposal also says to use each filing's own period start and end dates as inputs, not SEC EDGAR frames, because frames align facts to calendar periods within about 30 days and can mix reporting periods. The SEC quote behind this matched in an excerpt check but is not raw-verified ([Evidence](Evidence)).

Gate G on the [Roadmap](Roadmap) requires `infer` to rank the correct definition first for every registry entry, so the registry also becomes test data.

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

**Location: a separate repository under the maintainer's account** (`Karthik-beta`), created when the 0.6 registry work starts. Its name is not decided here.

**Reviewers: automated checks plus one human approval**, with these rules:

- Each entry holds its definition, the verbatim filing sentence it encodes, a link to the filing, and the period start and end dates that the filing reports, taken from the filing itself and not from EDGAR frames.
- CI runs every entry against a pinned, published version of fiscalclock and fails if any computed period differs from a reported one. CI also re-runs all entries when the pinned version changes.
- One approval from a maintainer of the registry repository is required to merge. The reviewer checks the citation and the reported dates against the filing; CI checks the arithmetic.
- An entry approved only by its own author, which is unavoidable while there is one maintainer, is marked as not independently reviewed until a second person approves it. The marker is part of the entry format.
- A second, independent approval becomes required once the registry has at least two maintainers. Changing that threshold later does not need a new ADR; the registry's contributing guide records it.

What decided it:

- **The research documents settle the separate repository.** Both describe a separate data repository, and AGENTS.md design rule 1 lists "the separate registry" as one of only three places where example definitions may live. A directory in this repository would blur that rule and tie corrections to the library's history, against the driver that corrections must not need a library release.
- **An organisation costs a move now for maintainers who do not exist yet.** Moving the main repository changes its URL, and every wiki and documentation link follows it. The registry can move into an organisation later if more maintainers join; that is a judgement about timing, not evidence.
- **Two approvals cannot work today.** The project has one maintainer, so requiring two would block every entry. Automated checks against the reported dates give a second, mechanical check that does not depend on people, and the review marker keeps the lack of independent review visible instead of hiding it.

## Consequences

Good:

- Registry corrections ship on their own schedule, without a library release.
- Every entry is tested against its filing's reported dates on every change, which addresses the proposal's "registry entries go stale or are wrong" risk ([Risks](Risks), R8).
- Readers can see which entries had an independent review.

Bad:

- Cross-repository CI: the registry must pin fiscalclock versions and follow new releases.
- Entering reported period dates by hand is error-prone; the reviewer must check them against the filing.
- Until a second maintainer joins, most entries carry the not-independently-reviewed marker.

What 0.6 must implement:

- The registry repository, its entry format (definition, citation, verbatim sentence, reported period dates, review marker) and its CI, as described on the [Agents-and-MCP](Agents-and-MCP) page.
- A test in this repository for Gate G that runs `infer` against every registry entry.
- A section on registry review in [CONTRIBUTING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/CONTRIBUTING.md) and [GOVERNANCE.md](https://github.com/Karthik-beta/fiscalclock/blob/main/GOVERNANCE.md), and a contributing guide in the registry repository.

Not decided here:

- The registry repository's name, its licence and how it is versioned (only that it is versioned apart from the core).
- How the MCP server and `describe` or `infer` fetch registry entries ([ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)).
- Whether the registry later moves into a GitHub organisation.

## Links

- [Agents-and-MCP](Agents-and-MCP), [Roadmap](Roadmap), [Risks](Risks), [Evidence](Evidence)
- [Issue #12](https://github.com/Karthik-beta/fiscalclock/issues/12)
- Related: [ADR-0004](ADR-0004-calendar-as-data-no-presets), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)
