# ADR-0008: Canonical JSON and calendar_id

Every definition has one canonical JSON form, and its `calendar_id` is the first 16 hexadecimal characters of the SHA-256 of that form.

Last reviewed: 31 Oct 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: the research proposal ("Canonical form and calendar identity") and the gap analysis, which found that no canonical form existed in an earlier draft. **Built in 0.1.0.**

## Context

Two definitions that differ only in key order, whitespace or written-out defaults describe the same calendar. Without a canonical form, caches, dimension tables, MCP calls and registry entries cannot recognise "the same calendar". The proposal makes the `calendar_id` the identity used across all of them, and stamps it on every row of the date dimension.

## Decision drivers

- Formatting differences must not change identity; any change in meaning must.
- The rules must be precise enough that Rust, Python and JavaScript produce the same bytes.
- The id should be short enough to store in every dimension row.

## Considered options

### Option 1: No identity; compare definitions structurally when needed

Pros:

- Nothing to specify.

Cons:

- Every consumer writes its own comparison, and a dimension table cannot say which calendar produced it.

### Option 2: Hash the raw input text

Pros:

- Trivial to compute.

Cons:

- Key order and whitespace change the id, so the same calendar gets many ids.

### Option 3: Canonical form plus a truncated SHA-256 (chosen)

Pros:

- Same calendar, same id, in every language.
- The canonical form itself is returned by `validate`, so a user can see exactly what was hashed.

Cons:

- Every rule of the canonical form becomes part of the public contract; changing one changes every id.
- Truncation to 64 bits trades collision resistance for length. The research documents give no analysis of this trade-off; it is an open question whether 16 characters is enough for registry-scale use.

## Decision

Option 3, as specified in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md) ("Canonical form and `calendar_id`"):

- `$schema` removed;
- optional fields with a default written out (`offset: 0`), and optional fields without a default written as `null`;
- object keys sorted by their UTF-8 bytes at every level;
- no insignificant whitespace, integers in plain decimal, minimal JSON string escapes.

`calendar_id` is the first 16 lower-case hexadecimal characters of the SHA-256 digest of the canonical form's UTF-8 bytes. The core uses the `sha2` crate, one of its three dependencies.

The proposal says every definition "carries" `spec_version` and `$schema`. In 0.1.0 `spec_version` is required, `$schema` is optional, and `$schema` is excluded from the canonical form so that pointing at a different schema URL does not change identity.

## Consequences

Good:

- `validate` returns `calendar_id` and the canonical text, so the id is checkable by hand.
- A definition with a repeated JSON key is rejected with `INVALID_JSON`, because it has more than one reading and therefore no single canonical form.

Bad:

- Adding a defaulted field in a later spec version changes the canonical form of existing definitions unless the new field is written only when present. Future spec changes must handle this explicitly.
- The id identifies the definition, not the library version that computed results from it.

## Links

- [Definition-Format](Definition-Format), [Agents-and-MCP](Agents-and-MCP)
- [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md), [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md) (`validate`, `dimension`)
- Related: [ADR-0009](ADR-0009-json-schema-from-rust-types), [ADR-0019](ADR-0019-cross-language-conformance-by-json)
