# Home

Welcome to the fiscalclock wiki! This page says what fiscalclock is, where it stands today and where each topic is documented.

Last reviewed: 9 Dec 2026

## What fiscalclock is

fiscalclock is an open-source fiscal calendar engine. You describe your organisation's fiscal calendar as a JSON definition, and fiscalclock tells you which fiscal year, quarter, period and week any date falls in, the bounds of every period, and the labels your organisation uses for them ([README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md)).

- All logic lives in one Rust core, the crate `fiscalclock` in [`crates/core`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/README.md).
- Thin Python and npm packages call the core's JSON API and return its JSON unchanged, so the same definition gives byte-identical results in Rust, Python and JavaScript. See [Architecture](Architecture).
- Accepted in [ADR-0041](ADR-0041-cross-language-contract) (11 Dec 2026): a stable C ABI from 0.5, `fiscalclock.h`, that passes the same JSON across a C boundary, and packages built on it for C and C++, .NET, Java and Kotlin, Go, Ruby and PHP before 1.0, each checked byte for byte against Rust. See [The bindings track](Roadmap#the-bindings-track).
- There are no built-in calendars. Well-known calendars such as NRF 4-5-4 appear only as example definitions in the documentation and the test vectors ([ADR-0004](ADR-0004-calendar-as-data-no-presets)).
- Results are used for financial reporting dates, so every behaviour is backed by a cited source or an independent check. See [Testing-Strategy](Testing-Strategy) and [Evidence](Evidence).

Holidays, business days, working hours, pay periods and sprints are out of scope ([ADR-0015](ADR-0015-scope-boundaries)).

## Status as of 31 Oct 2026

- **Built and tested:** version 0.1.0 of the Rust crate, the Python package and the npm package. CI run [41222104138](https://github.com/Karthik-beta/fiscalclock/actions/runs/41222104138) passed on Linux, macOS and Windows, and the release dry run [41222111858](https://github.com/Karthik-beta/fiscalclock/actions/runs/41222111858) built every package and passed its smoke tests.
- **Released:** 0.1.0 is on [crates.io](https://crates.io/crates/fiscalclock), [PyPI](https://pypi.org/project/fiscalclock/) and [npm](https://www.npmjs.com/package/fiscalclock) since 31 Oct 2026 ([v0.1.0](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.1.0)). Releases are published only by [`release.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/release.yml) from a version tag, with trusted publishing and the maintainer's approval.
- **Planned:** calendars whose year rule changes, with transition periods (0.2); table years and other irregular shapes (0.3); a richer calendar table, range operations and a CLI that exports it (0.4); the MCP server, `infer` and a definition registry (0.5); a dbt package and warehouse recipes (0.6); comparable periods, equivalent day and proration (0.7). See [Roadmap](Roadmap).

## Page map

### Start

| Page | What it covers |
| --- | --- |
| [Home](Home) | This page: what fiscalclock is, its status, and the page map. |
| [Glossary](Glossary) | The terms every page uses, and the words to avoid. |
| [Roadmap](Roadmap) | Six phases and the gate of checks that closes each one. |

### Design

| Page | What it covers |
| --- | --- |
| [Analysis](Analysis) | How fiscal calendars work in practice and what existing tools cover. |
| [Evidence](Evidence) | The source or reproducible check behind each factual claim. |
| [PDR](PDR) | Product design requirements: problem, goals, requirements and acceptance criteria. |
| [Definition-Format](Definition-Format) | The five blocks of a definition, field by field, with validation codes and worked examples. |
| [Semantics](Semantics) | Half-open intervals, labels, date inputs, the supported range and year numbering; planned comparison and proration rules. |
| [Architecture](Architecture) | One Rust core and thin bindings, the JSON API boundary, the cross-binding check and the release pipeline. |
| [Agents-and-MCP](Agents-and-MCP) | The planned agent contract: `describe`, `infer`, `explain`, the MCP tools and the registry. |
| [Testing-Strategy](Testing-Strategy) | Conformance vectors, the differential test, property tests and what is still planned. |

### Decisions

| Page | What it covers |
| --- | --- |
| [ADR-Index](ADR-Index) | Every architecture decision record, with its status. |

### Design system

| Page | What it covers |
| --- | --- |
| [Design-System](Design-System) | The visual identity and design system: principles, every design page, and where the source files live. |
| [Logo-Guidelines](Logo-Guidelines) | The `[ )` logo, its variants, clear space, minimum sizes and misuse. |
| [Colour-System](Colour-System) and [Typography](Typography) | The palette, light and dark themes with contrast ratios, and the IBM Plex type system. |
| [Design-Tokens](Design-Tokens) | The machine-readable design values in [`design/tokens/`](https://github.com/Karthik-beta/fiscalclock/tree/main/design/tokens) and how to build them. |
| [Asset-Inventory](Asset-Inventory) | Every logo, icon, card and banner file, its sizes and where to use it. |

### Project

| Page | What it covers |
| --- | --- |
| [Risks](Risks) | Known risks with likelihood, impact, mitigation and the phase that owns each one. |

## How to help

Report a wrong result, propose a calendar shape or suggest a documentation fix through the [issue forms](https://github.com/Karthik-beta/fiscalclock/issues/new/choose). Read [CONTRIBUTING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/CONTRIBUTING.md) first. Real-world calendars with a cited source are especially useful as conformance vectors.

<!-- cspell:ignore Kotlin -->
