# ADR-0009: JSON Schema generated from Rust types

The JSON Schema for definitions and outputs will be generated from the core's Rust types, not written by hand, and every conformance vector's definition will be validated against it.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: the research proposal ("Built for AI agents") and the gap analysis ("Schema drift"). **Implementation planned for 0.4** on the [Roadmap](Roadmap); publication at a versioned URL is planned for 0.6 (0.2 and 0.4 until [ADR-0031](ADR-0031-themed-releases)). **Not built in 0.1.0.**

## Context

The proposal wants a JSON Schema for every definition and output, published at a stable, versioned URL, so that editors and agents can validate a definition before running anything. The gap analysis warned that a hand-written schema will drift from the Rust types, and suggested generating it from the types (for example with schemars) and testing that every conformance vector validates.

In 0.1.0 the definition format is specified in prose in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md), and validation happens in the core. The only JSON Schema in the repository is [`conformance/schema/vector.schema.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/schema/vector.schema.json), which describes vector files, not definitions.

## Decision drivers

- The schema must never disagree with what the core accepts.
- Agents and editors need a machine-readable contract.
- Core dependencies are limited, and adding one needs the maintainer's agreement ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)).

## Considered options

### Option 1: Hand-written schema

Pros:

- No new dependency; full control over descriptions and examples.

Cons:

- Drifts from the types unless a test catches every difference.

### Option 2: Schema generated from the Rust types (chosen)

Pros:

- One source of truth: changing a type changes the schema.

Cons:

- Needs a generator. If it is a crate such as schemars, it is a new core dependency, possibly behind a feature, and needs the maintainer's agreement.
- Some rules cannot be expressed in JSON Schema (whole-range checks such as `YEAR_NUMBER_COLLISION`), so the schema is a necessary check, not a sufficient one.

### Option 3: No schema; rely on `validate`

Pros:

- No extra artefact.

Cons:

- Editors and agents cannot check a definition without running the library.

## Decision

Option 2. The schema is generated from the core's types and checked against every conformance vector's definition. The generator and whether it is a feature-gated dependency are decided when the work starts, with the maintainer's agreement.

## Consequences

Good:

- The schema cannot silently drift from the core.
- Gate G on the [Roadmap](Roadmap) requires every vector's definition to validate against the published schema.

Bad:

- 0.1.0 ships without a schema, so the `$schema` field has nothing official to point at yet. The core ignores `$schema` ([ADR-0008](ADR-0008-canonical-json-and-calendar-id)).
- Validation rules outside JSON Schema's reach still live only in the core, so a schema-valid definition can fail `validate`.

## Links

- [Definition-Format](Definition-Format), [Agents-and-MCP](Agents-and-MCP), [Roadmap](Roadmap)
- [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md)
- Related: [ADR-0008](ADR-0008-canonical-json-and-calendar-id), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)

<!-- cspell:ignore schemars -->
