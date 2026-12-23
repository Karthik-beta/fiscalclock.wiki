# ADR-0046: Release 0.5 without the Go and .NET packages and the registry

0.5.0 ships the MCP server, `describe`, `infer`, the published JSON Schema, the usage guide for coding agents, the `fiscalyear` compatibility module, and the C ABI with its C package. The Go and .NET packages and the definition registry move to 0.6.0.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation)** on 23 Dec 2026: the maintainer asked for 0.5 to be released as soon as possible and delegated the decisions. It amends the release tables of [ADR-0039](ADR-0039-interoperability-release-and-quality-track) and [ADR-0041](ADR-0041-cross-language-contract), and Gates F and G on the [Roadmap](Roadmap).

## Context

As planned, 0.5 holds nine deliverables. Two groups depend on things outside this repository:

- The Go package lives in a second repository, and the .NET package needs a NuGet account and a trusted-publishing policy ([ADR-0041](ADR-0041-cross-language-contract#distribution)). Both also build on the C ABI, so they can start only after it.
- The registry is a separate repository ([ADR-0027](ADR-0027-registry-location-and-reviewers)), whose value comes from contributed entries, which the Roadmap already opens in 0.6.

The other deliverables can be built in parallel in this repository.

## Decision drivers

- Release the agent tooling early.
- No published interface is rushed: anything released must still meet its gate.

## Considered options

### Option 1: Keep the whole 0.5 scope

Pros: the plan stays as announced. Cons: the agent tooling waits for two registries' accounts and two new repositories.

### Option 2: Move Go, .NET and the registry to 0.6 (chosen)

Pros: 0.5 depends only on this repository and the registries it already uses; Go and .NET are built on a C ABI that has been released and tested. Cons: 0.6 becomes larger; agents have no registry to look calendars up in until then.

### Option 3: Also move the C ABI to 0.6

Pros: the smallest 0.5. Cons: the C ABI is independent work, so moving it does not bring 0.5 forward, and it would delay every language that builds on it.

## Decision

Option 2.

- **Gate F item 2** becomes: `infer` returns the correct definition first, or tied for first with every definition the dates cannot tell apart, for every cited definition in `conformance/vectors/cited/` whose shape `infer` covers, given its reported period end dates. Each cited definition outside that shape is listed with the reason.
- **Gate F item 4** (registry entries) moves to Gate G.
- **Gate F item 6** keeps its C ABI part. Its Go and .NET part moves to Gate G.
- Every other Gate F item, and the items ADR-0040 adds, are unchanged.

## Consequences

Good: 0.5 needs no new account, registry or repository.

Bad: 0.6 gains Go, .NET and the registry on top of the dbt package, Java, Kotlin and Ruby, and may itself need splitting.

## Links

- [Roadmap](Roadmap), [ADR-0027](ADR-0027-registry-location-and-reviewers), [ADR-0039](ADR-0039-interoperability-release-and-quality-track), [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track), [ADR-0041](ADR-0041-cross-language-contract)
