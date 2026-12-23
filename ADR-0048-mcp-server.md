# ADR-0048: MCP server design

A private crate, `crates/mcp`, holds the whole Model Context Protocol (MCP) server as one function from a message to a reply. The Python and npm packages compile it in and add only a loop over standard input and output, so both give the same bytes. It supports MCP revision 2026-07-28 and the two revisions before it.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation)** on 23 Dec 2026: the maintainer delegated the 0.5 decisions. It carries out [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages), which decided that the server ships in the npm and PyPI packages.

## Context

- ADR-0013 asks for a server built against the MCP revision current at release, read-only tools, structured content that matches each tool's output schema with the same JSON as text, and a listing in the MCP registry.
- As of 23 Dec 2026 the latest dated revision is 2026-07-28 ([specification](https://modelcontextprotocol.io/specification/2026-07-28)). It has no handshake: each request states its protocol version and client capabilities in `_meta`, and `server/discover` replaces `initialize` ([versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), [discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)). Clients of earlier revisions open with `initialize` ([2025-11-25 lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)).
- Over stdio, a message is one line of JSON-RPC, nothing else may be written to standard output, and the server should exit when its input closes ([stdio transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)).
- The official [conformance tool](https://github.com/modelcontextprotocol/conformance), version 0.2.0, tests a server only through a URL. It cannot start a stdio server.
- The core's JSON API already returns the results and errors the tools need, and rejects repeated keys in a definition.

## Decision drivers

- Identical replies from both packages, checked byte for byte.
- No calendar logic outside the core.
- Clients of the current revision and those not yet updated both work.
- A small addition to the npm package, which has a size budget.
- Safe to auto-approve: read-only, no network, bounded input and output.

## Considered options

### Option A: One Rust function, two stdio loops (chosen)

Pros:

- One implementation, so the packages cannot differ except in the loop.
- A pure function is simple to test and to fuzz.
- No dependency beyond `serde` and `serde_json`, which the core already has.

Cons:

- The project maintains the protocol handling itself and must follow new revisions.
- The server is in the binary of every library user, including those who never run it.

### Option B: The official Python and TypeScript SDKs

Pros:

- The SDKs follow the protocol's revisions.

Cons:

- Two implementations, whose replies would differ in detail.
- Each package would gain runtime dependencies. Neither has any now.

### Option C: A Rust MCP SDK

Pros:

- One implementation, with the protocol handled by others.

Cons:

- An SDK that owns its transport does not fit a function called from Python and WebAssembly.
- More code in the WebAssembly file.

## Decision

Option A. A tools-only stdio server needs six methods and one line of framing, which is little enough to write by hand.

**Protocol**

- Revision 2026-07-28 for a request that carries its `_meta` fields, and for `server/discover`. Any other request is answered under the earlier revisions, 2025-11-25 and 2025-06-18. `initialize` with another version gets 2025-11-25 in reply. Revisions before 2025-06-18 have no structured content, so they are not supported.
- The server keeps no session, so the order of messages does not matter.
- Errors: malformed JSON is `-32700`. A message that is not one JSON object, a batch, a repeated member, or an id that is neither a string nor an integer is `-32600`. An unknown method is `-32601`. An unknown tool or malformed parameters is `-32602`, and an unsupported version `-32022` with the supported ones. A notification gets no reply. Batches exist only in revision 2025-03-26 ([2025-06-18 changes](https://modelcontextprotocol.io/specification/2025-06-18/changelog)).
- Only tools are offered. `subscriptions/listen`, prompts and resources are unknown methods, and the server does not declare them.

**Tools**

- `validate_calendar`, `locate_dates`, `get_period` and `list_periods`. Each is one entry in a table: name, texts, schemas and a function over the JSON API. The other tools of ADR-0013 are added as entries.
- Every call passes the definition. No tool stores or names a calendar.
- An error of the library is a tool error (`isError`) whose text is the library's `errors` JSON, unchanged except that a bad date's path becomes `dates[i]`. It has no structured content, because it does not match the output schema. The server's own argument errors use `INVALID_ARGUMENT` in the same form.
- `get_period` returns the period's label in every naming scheme that has one, and refuses a label together with a level, year or index instead of choosing between them.
- All tools are marked read-only, idempotent and closed-world.

**Limits**

- 1 MiB for a message and for a result, and 100 dates in a call. A longer line is rejected without being stored. The core limits a range to 146,097 days.

**Packages**

- Both have a command called `fiscalclock-mcp`: `uvx --from fiscalclock fiscalclock-mcp` and `npx -y -p fiscalclock fiscalclock-mcp`. A Python command named `fiscalclock` would let `uvx fiscalclock` run the server, but would clash with the command-line interface ([ADR-0044](ADR-0044-command-line-interface-and-export-formats)).
- `server.json`, for the [MCP registry](https://github.com/modelcontextprotocol/registry), lists only the npm package. A registry entry names a package, not a command. `npx fiscalclock` runs the package's only command, but `uvx fiscalclock` fails because no command has the package's name. The PyPI package is documented instead.

**Checks**

- One session of messages with expected replies runs against the Rust function. Both packages replay it through their real commands on every CI platform, and all transcripts must be identical.
- Every tool result in it is validated against the tool's output schema.
- A fuzz target sends arbitrary text as a message and as a definition.
- CI runs the conformance tool on the Python command through a small HTTP bridge used only in tests: the scenarios `server-stateless`, `tools-list` and `caching` for 2026-07-28, and `server-initialize`, `ping` and `tools-list` for 2025-11-25. Eight checks are listed as expected failures. One tests HTTP headers, four need the tool's own diagnostic tools, and three ask for prompts and resources. The tool's other server scenarios call tools, prompts or resources of its example server. HTTP status codes in the results are the bridge's, not the server's.

## Consequences

Good:

- A new tool is one table entry, and appears in both packages at once.
- An agent gets the errors that library users get, with codes, paths and hints.

Bad:

- A new MCP revision needs a change here. The conformance tool and the version list show what to change.
- "Passes the conformance checks" in Gate F item 1 means the scenarios above, not the whole suite, which no tools-only stdio server can run.
- Users who start from the MCP registry need Node.js.

## Links

- [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages), [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0044](ADR-0044-command-line-interface-and-export-formats), [Agents-and-MCP](Agents-and-MCP), [Roadmap](Roadmap)
- [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) and [requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/index) in the MCP specification
