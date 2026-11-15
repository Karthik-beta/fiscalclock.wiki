# ADR-0013: MCP server shipped through the npm and PyPI packages

The CLI and Model Context Protocol server will be reachable through the existing npm and PyPI packages, so agents can run them with `npx` or `uvx` without a separate install.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: the research proposal ("MCP server and CLI") and the gap analysis ("Agent and data-team gaps"). **Planned for 0.6** on the [Roadmap](Roadmap) (0.4 until [ADR-0031](ADR-0031-themed-releases)). **Not built in 0.1.0**; [`cli/`](https://github.com/Karthik-beta/fiscalclock/blob/main/cli/README.md) holds only a README.

## Context

The proposal designs for agents: a machine-readable contract, a way to get the right calendar, answers an agent can check, and errors it can fix. An MCP server is how agents call the library. The gap analysis noted that a separate Rust binary is one more thing to install, and recommended exposing the server from the npm and PyPI packages, listing it in the MCP registry, and targeting the current MCP revision.

As of 31 Oct 2026 the current MCP specification revision is 2026-07-28 ([MCP specification](https://modelcontextprotocol.io/specification)). The proposal plans nine tools, all read-only and pure: `validate_calendar`, `describe_calendar`, `infer_calendar`, `locate_dates`, `get_period`, `list_periods`, `split_range`, `comparable_period` and `map_period`. Folding label parsing and formatting into `get_period` keeps the list at nine (see [Agents-and-MCP](Agents-and-MCP)).

## Decision drivers

- Zero extra install for agent users who already have Node.js or `uv`.
- The server must give the same answers as the libraries.
- Tools must be safe to auto-approve.

## Considered options

### Option 1: A standalone Rust binary

Pros:

- One small native executable; no Node.js or Python needed.

Cons:

- Users must download a binary per platform, or install a Rust toolchain.

### Option 2: Exposed through the npm and PyPI packages (chosen)

Pros:

- `npx` and `uvx` fetch and run it on demand.
- Reuses the packages and release pipeline that already exist.

Cons:

- The server's startup time and footprint are those of the host runtime.
- Two distributions to test, each with its own entry point.

### Option 3: A hosted remote MCP server

Pros:

- Nothing to install at all.

Cons:

- Someone must operate a service, and users send their calendar definitions to it.

## Decision

Option 2. The server and CLI are built against the MCP revision current at release, run from the npm and PyPI packages with `npx` or `uvx`, and are listed in the MCP registry. Every tool is read-only and pure. Results carry structured content matching each tool's output schema, plus the same JSON as text. All logic goes through the core's JSON API; the repository map forbids CLI logic the JSON API cannot reach.

## Consequences

Good:

- Agents get the same results as library users, because both call the same core.
- Gate G requires the server to pass the MCP specification's conformance checks for the revision current at release.

Bad:

- The MCP revision may change before 0.6; "current at release" means the target moves. The 2026-07-28 revision is a fact as of 31 Oct 2026, not a commitment.
- `describe` and `infer`, which several tools need, are not designed in detail yet.

## Links

- [Agents-and-MCP](Agents-and-MCP), [Roadmap](Roadmap), [Architecture](Architecture)
- [MCP specification](https://modelcontextprotocol.io/specification)
- Related: [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0009](ADR-0009-json-schema-from-rust-types), [ADR-0027](ADR-0027-registry-location-and-reviewers)
