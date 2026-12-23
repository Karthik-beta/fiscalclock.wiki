# ADR index

This page lists every Architecture Decision Record for fiscalclock, with its status and the release it concerns, and explains how to propose a new one.

Last reviewed: 23 Dec 2026

ADRs follow the MADR layout described in [ADR-0001](ADR-0001-record-architecture-decisions). **Accepted** decisions are **Decided**; **Proposed** decisions are open and are not implemented. "Delegation" means the maintainer asked for the roadmap and 0.1.0 to be decided and built without them; those ADRs were accepted on 31 Oct 2026 and may be revisited. 0.1.0 was released on 31 Oct 2026 ([v0.1.0](https://github.com/Karthik-beta/fiscalclock/releases/tag/v0.1.0)). ADRs 0022, 0024 and 0027 were accepted under the same delegation on 1 Nov 2026. [ADR-0031](ADR-0031-themed-releases), accepted by the maintainer on 15 Nov 2026, split the old 0.2 plan into 0.2, 0.3 and 0.4 and moved the later releases back by two numbers; the Release column below follows it.

## All ADRs

| Number | Title | Status | Release |
| --- | --- | --- | --- |
| 0001 | [Record architecture decisions with ADRs](ADR-0001-record-architecture-decisions) | Accepted (maintainer decision) | All |
| 0002 | [Single Rust core with thin bindings](ADR-0002-single-rust-core-with-thin-bindings) | Accepted | 0.1.0 (built) |
| 0003 | [Own date type, no date-crate dependency in the core](ADR-0003-own-date-type) | Accepted | 0.1.0 (built); optional conversions 0.4 |
| 0004 | [Calendar as data with no presets; registry outside the API](ADR-0004-calendar-as-data-no-presets) | Accepted | 0.1.0 (built); registry 0.5 |
| 0005 | [Independent definition blocks](ADR-0005-independent-definition-blocks) | Accepted | 0.1.0 (built); `exceptions.history` 0.2; `exceptions.overrides` not scheduled (ADR-0038) |
| 0006 | [Civil dates only](ADR-0006-civil-dates-only) | Accepted | 0.1.0 (built); zone helper not scheduled |
| 0007 | [Half-open intervals](ADR-0007-half-open-intervals) | Accepted | 0.1.0 (built) |
| 0008 | [Canonical JSON and `calendar_id`](ADR-0008-canonical-json-and-calendar-id) | Accepted | 0.1.0 (built) |
| 0009 | [JSON Schema generated from Rust types](ADR-0009-json-schema-from-rust-types) | Accepted (implementation planned for 0.4) | 0.4; published schema 0.5 |
| 0010 | [Structured errors; ambiguity is an error](ADR-0010-structured-errors-ambiguity-is-an-error) | Accepted | 0.1.0 (built); `TEMPLATES_AMBIGUOUS` not in spec version 1 (ADR-0037) |
| 0011 | [PyO3 and maturin with abi3 plus free-threaded wheels](ADR-0011-pyo3-maturin-abi3-and-free-threaded-wheels) | Accepted | 0.1.0 (built) |
| 0012 | [Arrow PyCapsule Interface as the Python bulk path](ADR-0012-arrow-pycapsule-bulk-path) | Accepted (planned for 0.4) | 0.4 |
| 0013 | [MCP server shipped through the npm and PyPI packages](ADR-0013-mcp-server-in-npm-and-pypi-packages) | Accepted (planned for 0.5) | 0.5 |
| 0014 | [Dual MIT / Apache-2.0 licence](ADR-0014-dual-mit-apache-licence) | Accepted | 0.1.0 (applied) |
| 0015 | [Scope boundaries](ADR-0015-scope-boundaries) | Accepted | All |
| 0016 | [Required modes for equivalent day and proration basis](ADR-0016-required-modes-equivalent-day-and-proration) | Accepted | Proration 0.4; equivalent day 0.5 |
| 0017 | [Pure, deterministic core with no global state](ADR-0017-pure-deterministic-core) | Accepted (maintainer decision) | 0.1.0 (built) |
| 0018 | [Supported date range 0001-01-02 to 9999-12-30](ADR-0018-supported-date-range) | Accepted (maintainer decision) | 0.1.0 (built) |
| 0019 | [Cross-language conformance by comparing JSON output](ADR-0019-cross-language-conformance-by-json) | Accepted (maintainer decision) | 0.1.0 (built) |
| 0020 | [npm build with wasm-bindgen](ADR-0020-npm-build-with-wasm-bindgen) | Accepted (delegation) | 0.1.0 (built) |
| 0021 | [exceptions, history, transitions and table years ship in 0.2](ADR-0021-exceptions-and-table-years-release) | Accepted (delegation); amended by ADR-0031 and ADR-0032 | 0.1.0 (rejects them); history and transitions 0.2; the rest 0.3 |
| 0022 | [Whether table years accept period boundaries](ADR-0022-table-years-with-period-boundaries) | Accepted (delegation) | 0.3 (built on `main`) |
| 0023 | [Week numbering has no default; 0.1.0 supports `contains_start` only](ADR-0023-week-numbering-without-default) | Accepted (delegation) | 0.1.0 (built); `first_full` not scheduled (ADR-0036) |
| 0024 | [`stub` semantics for fixed-date years with week-based periods](ADR-0024-stub-semantics) | Accepted (delegation) | 0.3 |
| 0025 | [Minimum supported versions: Rust 1.85, Python 3.10, Node.js 22](ADR-0025-minimum-supported-versions) | Accepted (delegation) | 0.1.0 (applied) |
| 0026 | [Project name fiscalclock](ADR-0026-project-name) | Accepted (delegation) | 0.1.0 (not yet claimed) |
| 0027 | [Definition registry location and reviewers](ADR-0027-registry-location-and-reviewers) | Accepted (delegation) | 0.5 |
| 0028 | [The anchor weekday derives from `week.starts_on`](ADR-0028-anchor-weekday-from-week-start) | Accepted (delegation) | 0.1.0 (built) |
| 0029 | [Year numbers must be unique; majority naming in 0.1.0](ADR-0029-unique-year-numbers-and-majority-naming) | Accepted (delegation); amended by ADR-0032 | 0.1.0 (built); skips at a change 0.2 |
| 0030 | [Type-safe public API in every package](ADR-0030-type-safe-public-api-in-every-package) | Proposed | Not scheduled |
| 0031 | [Split Phase 2 into themed releases; 0.2.0 is calendars that change](ADR-0031-themed-releases) | Accepted (maintainer decision, 15 Nov 2026) | 0.2 to 1.0 (plan) |
| 0032 | [Year-rule history and transition periods](ADR-0032-year-rule-history-and-transitions) | Accepted (maintainer decision, 15 Nov 2026) | 0.2 |
| 0033 | [The `anchored` subdivision and `RULE_CONFLICT`](ADR-0033-anchored-subdivision-and-rule-conflict) | Accepted (maintainer decision, 21 Nov 2026) | 0.3 |
| 0034 | [Special periods](ADR-0034-special-periods) | Accepted (maintainer decision, 21 Nov 2026) | 0.3 |
| 0035 | [`extra_week.standalone` and `extra_week.by_year` are deferred](ADR-0035-extra-week-standalone-and-by-year) | Accepted (maintainer decision, 21 Nov 2026) | Not scheduled |
| 0036 | [`first_full` week numbering is deferred](ADR-0036-first-full-week-numbering-deferred) | Accepted (maintainer decision, 21 Nov 2026) | Not scheduled |
| 0037 | [Eras, and no `TEMPLATES_AMBIGUOUS` in spec version 1](ADR-0037-eras-and-templates-ambiguous) | Accepted (maintainer decision, 21 Nov 2026) | 0.3 (eras) |
| 0038 | [`exceptions.overrides` is deferred](ADR-0038-exceptions-overrides-deferred) | Accepted (maintainer decision, 21 Nov 2026) | Not scheduled |
| 0039 | [Order the releases before 1.0 for adoption, and add a quality track](ADR-0039-interoperability-release-and-quality-track) | Accepted (8 Dec 2026) | 0.4 to 1.0 |
| 0040 | [Add adversarial testing to the quality track, and make mutation testing a gate item](ADR-0040-adversarial-testing-in-the-quality-track) | Accepted (11 Dec 2026); amends ADR-0039 | 0.4 to 1.0 |
| 0041 | [Cross-language contract](ADR-0041-cross-language-contract) | Accepted (11 Dec 2026), C ABI moved to 0.5; adds to ADR-0039 | 0.4 to 1.0 |
| 0042 | [Dimension columns for positions, running numbers and lengths](ADR-0042-dimension-columns-for-0-4) | Accepted (11 Dec 2026) | 0.4 |
| 0043 | [Range operations: overlapping periods, period-to-date and trailing periods](ADR-0043-range-operations) | Accepted (11 Dec 2026) | 0.4 |
| 0044 | [Command-line interface and its export formats](ADR-0044-command-line-interface-and-export-formats) | Accepted (11 Dec 2026) | 0.4 |
| 0045 | [Limits on label text](ADR-0045-limits-on-label-text) | Accepted (17 Dec 2026) | 0.4 |
| 0046 | [Release 0.5 without the Go and .NET packages and the registry](ADR-0046-scope-of-0-5) | Accepted (delegation, 23 Dec 2026); amends ADR-0039 and ADR-0041 | 0.5, 0.6 |
| 0047 | [`describe` and `infer`](ADR-0047-describe-and-infer) | Accepted (delegation, 23 Dec 2026) | 0.5 |
| 0048 | [MCP server design](ADR-0048-mcp-server) | Accepted (delegation, 23 Dec 2026) | 0.5 |
| 0049 | [`fiscalyear` compatibility module](ADR-0049-fiscalyear-compatibility-module) | Accepted (delegation, 23 Dec 2026) | 0.5 |
| 0050 | [Usage guide for coding agents](ADR-0050-usage-guide-for-coding-agents) | Accepted (delegation, 23 Dec 2026) | 0.5 |
| 0051 | [dbt package](ADR-0051-dbt-package) | Accepted (delegation, 23 Dec 2026) | 0.6 |
| 0052 | [pandas accessor](ADR-0052-pandas-accessor) | Accepted (delegation, 23 Dec 2026) | 0.6 |

## Contradictions in the source documents

The [PDR](PDR) lists contradictions D1 to D12 found in the research documents. These ADRs name the ones they touch:

| Contradiction | ADR | State |
| --- | --- | --- |
| D1, `stub` shape | [ADR-0024](ADR-0024-stub-semantics) | Resolved (implementation planned for 0.3) |
| D2, `year_number: "table"` and boundary numbers | [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming) | Resolved by ADR-0022 (built on `main` for 0.3.0) |
| D3, anchor weekday | [ADR-0028](ADR-0028-anchor-weekday-from-week-start) | Resolved |
| D4, week sums in fixed-date years | [ADR-0024](ADR-0024-stub-semantics) | Resolved (implementation planned for 0.3) |
| D5, five or seven oracles | [ADR-0019](ADR-0019-cross-language-conformance-by-json) | Noted; does not affect the decision |
| D6, release of `equivalent_day` | [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration) | Follows the proposal's order (0.3 in the proposal; 0.5 since ADR-0031) |
| D10, unsourced naming claims | [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming) | Open |
| D11, Care.com divergence years | [ADR-0021](ADR-0021-exceptions-and-table-years-release), [ADR-0033](ADR-0033-anchored-subdivision-and-rule-conflict) | Resolved by ADR-0033 (implementation planned for 0.3) |
| D12, `anchored` and special periods in v0.1 | [ADR-0021](ADR-0021-exceptions-and-table-years-release) | Resolved for 0.1.0 |

D7, D8 and D9 do not concern a design decision recorded here; the PDR and the [Evidence](Evidence) page cover them.

## How to propose a new ADR

[AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) ("When an ADR is required") requires an ADR before changing the definition format, the result of any operation for a valid input, the public API or error codes, core dependencies, supported versions, scope or licence. To propose one:

1. Take the next free number and write the page as `ADR-NNNN-short-slug`, in the MADR layout of the existing ADRs: Status, Context, Decision drivers, Considered options with honest pros and cons, Decision, Consequences, Links.
2. Give it the status **Proposed**, with the date. If it would replace an accepted ADR, link that ADR; do not edit the accepted one.
3. Open a thread in the Design decisions category of [Discussions](https://github.com/Karthik-beta/fiscalclock/discussions) and link it from the ADR. The category does not exist yet; until the maintainer creates it, link the issue or pull request where the change is discussed.
4. Add a row to the table above.
5. Do not implement a Proposed decision as if it were accepted. When it is accepted, update its status, and mark any ADR it replaces as Superseded with a link.

## Links

- [Home](Home), [PDR](PDR), [Roadmap](Roadmap), [Glossary](Glossary)
- [CONTRIBUTING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/CONTRIBUTING.md), [GOVERNANCE.md](https://github.com/Karthik-beta/fiscalclock/blob/main/GOVERNANCE.md)
