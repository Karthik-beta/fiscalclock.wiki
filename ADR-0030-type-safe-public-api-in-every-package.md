# ADR-0030: Type-safe public API in every package

Every package's public API is statically typed in its own language's type system, closed sets are closed types, the types come from or are checked against the core's Rust types, and CI type-checks each package from a consumer's side.

Last reviewed: 1 Nov 2026

## Status

**Proposed** on 1 Nov 2026 by the maintainer. Not accepted and not implemented. No release is scheduled. Discussed in [#38](https://github.com/Karthik-beta/fiscalclock/issues/38).

## Context

People use fiscalclock's results for financial reporting dates ([PDR](PDR)). A type checker that catches a wrong level name, a misspelt error code or a missing field before the code runs removes one class of silent mistakes. Today the three packages give very different static guarantees.

**Rust crate.** The typed API ([FR-080](PDR#packages-and-bindings)) already uses closed types: `Level` is an enum, `Error.code` is the `ErrorCode` enum, and dates are the core's `Date` ([`crates/core/src/error.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/src/error.rs), [`crates/core/src/calendar.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/src/calendar.rs)). A `Definition` can only be built from JSON text with `Definition::from_json`, so there is no typed way to write a definition in Rust.

**Python package.** The package ships `py.typed` and the `Typing :: Typed` classifier ([`pyproject.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/pyproject.toml)). Several public types are still open where the spec fixes the shape ([`__init__.py`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/python/fiscalclock/__init__.py)):

- `Period.level` is `str`, although `Level` is defined as a `Literal` in the same module.
- `FiscalclockError.code` is `str`; `errors` is `list[dict[str, Any]]`; `details` is `dict[str, Any]`.
- `validate` and `explain` return `dict[str, Any]`; `dimension` returns `list[dict[str, Any]]`.
- A definition is `Union[str, Mapping[str, Any]]`.

**npm package.** The package ships declarations in `dist/index.d.ts` and names them in the `types` condition of `exports` ([`package.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/package.json)). The same kinds of gap exist ([`ts/index.ts`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/ts/index.ts)): `ErrorObject.code` is `string`, `details` is `unknown`, `dimension` returns `Record<string, unknown>[]`, and a definition is `string | object`. There is no top-level `types` field. Two observations follow from that, checked on 1 Nov 2026:

- With TypeScript 5.9.3 and `moduleResolution: node10`, `import { FiscalCalendar } from "fiscalclock"` fails with TS2307 ("Cannot find module 'fiscalclock' or its corresponding type declarations"). Under `nodenext` and `bundler` the types resolve and a wrong assignment such as `const n: number = cal.locate("2026-01-01").date` is reported as TS2322. To reproduce, install `fiscalclock@0.1.0` and `typescript@5.9.3` in an empty ES-module project and run `npx tsc --noEmit --strict` on that file under each setting.
- The [npm page for fiscalclock](https://www.npmjs.com/package/fiscalclock) shows no TypeScript indicator. The [npm page for workclock](https://www.npmjs.com/package/workclock) shows one titled "This package contains built-in TypeScript declarations", and workclock's manifest has a top-level `"types": "./node.d.ts"` (`npm view workclock types`). That the missing field causes the missing indicator is **inferred** from comparing the two manifests; it is not confirmed by npm documentation.

**CI.** No workflow type-checks any package from a consumer's side. The npm build runs `tsc` only to compile the TypeScript layer ([`scripts/build.mjs`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/scripts/build.mjs)). Nothing would catch a declaration that stops resolving or a type that widens.

## Decision drivers

- A mistake a type checker can catch should be caught before the code runs, in every language, not only in Rust.
- The packages must not drift apart: the same closed set (levels, error codes) must be closed in all three ([ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0019](ADR-0019-cross-language-conformance-by-json)).
- Types must not drift from the core. A hand-written copy of a Rust enum in Python and TypeScript can fall behind the error catalogue in [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error-catalogue).
- The `*_json` methods return the core's JSON unchanged (AGENTS.md design rule 9). Typing must sit on top of them, not change them.
- Static types are not a guarantee in Python or JavaScript, where callers can ignore them. Runtime validation at the boundary must stay ([ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error)).
- Core dependencies are limited, and adding one needs the maintainer's agreement (AGENTS.md).

## Considered options

### Option 1: Keep best-effort types per binding

Pros:

- No work and no new tooling.

Cons:

- The gaps listed in Context stay, and nothing stops new ones.
- Rust users get closed types that Python and TypeScript users do not.

### Option 2: Fix the TypeScript layer only

Pros:

- Small change that addresses the npm symptom (TS2307 under `node10`, no indicator on npm).

Cons:

- Python keeps `Any` in its public signatures, so the packages give different guarantees.
- No rule stops the same gaps from returning.

### Option 3: A type-safety rule for every package, with consumer-side checks in CI (proposed)

Pros:

- One rule, checkable by a reviewer and by CI, for all three packages.
- Closed sets are closed everywhere, and a new error code shows up as a type change in every package.
- Fits [ADR-0009](ADR-0009-json-schema-from-rust-types): the same Rust types that generate the JSON Schema can generate or check the binding types.

Cons:

- Narrowing a type (for example `Period.level` from `str` to `Level`, or `code` from `str` to a union of codes) is a breaking change at the type level for callers who relied on the wider type.
- Needs a way to generate or check binding types from Rust types. If that is a crate in the core, it is a new core dependency and needs the maintainer's agreement.
- More CI jobs.

### Option 4: Hand-written types with consumer-side checks, no link to the Rust types

Pros:

- No generator.

Cons:

- Types can drift from the core and the error catalogue unless every difference is caught by a test.

## Decision

**Proposed:** Option 3. If accepted, the following rule joins the design rules in [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) and [NFR-016](PDR#non-functional-requirements) in the PDR:

1. **Typed public API.** Every public function, method, property, class and constant in every package has a static type in that language's own type system. No public signature uses `Any` (Python), `unknown`, `any` or bare `object` (TypeScript) where `spec/` fixes the shape of the value.
2. **Closed sets are closed types.** Levels, error codes and any other value set the spec closes are an enum in Rust, a `Literal` union or enum in Python, and a string-literal union in TypeScript. Every field that holds one uses that type, including `Period.level` and the error `code`.
3. **Structured values are structured types.** Error `details`, `validate` results, `explain` steps and the fixed `dimension` columns have named types. Values the spec leaves open, such as label columns named by the definition's naming schemes, are typed as open maps and say so in their documentation.
4. **One source of types.** Binding types are generated from the core's Rust types, or checked against them in CI. The tool is chosen when the work starts, with the maintainer's agreement for any core dependency, as in ADR-0009.
5. **Types resolve everywhere they are supported.** The npm package names its declarations in a top-level `types` field as well as in `exports`. The Python package keeps `py.typed`.
6. **Consumer-side type checks in CI.** Each package has a usage file that is type-checked in strict mode as a consumer would: Python with a strict type checker, TypeScript under `nodenext`, `bundler` and `node10` resolution. The file includes lines that must fail to type-check, so a type that widens fails CI.
7. **Types do not replace validation.** Every input is still validated at runtime and every error still carries a code. The `*_json` methods keep their `string` to `string` signatures and return the core's JSON unchanged.

## Consequences

Good:

- A wrong level, error code or field name is reported by the type checker in Python and TypeScript, as it already is in Rust.
- A new error code appears as a type change in all three packages in the same pull request.
- The npm declarations resolve under `node10`, and the npm page can show its TypeScript indicator (expected, not confirmed; see Context).

Bad:

- Narrowed types are breaking changes at the type level and need a `!` commit and a changelog entry.
- More CI jobs, and a generator or checker to maintain.
- Static types still cannot stop a Python or JavaScript caller who ignores them; runtime checks stay.

## Links

- Tracking issue: [#38](https://github.com/Karthik-beta/fiscalclock/issues/38). The Design decisions category of Discussions does not exist yet, so the issue is where this ADR is discussed ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).
- [PDR](PDR#non-functional-requirements) (NFR-016), [ADR-Index](ADR-Index)
- [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md)
- Related: [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0009](ADR-0009-json-schema-from-rust-types), [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0019](ADR-0019-cross-language-conformance-by-json), [ADR-0020](ADR-0020-npm-build-with-wasm-bindgen)

<!-- cspell:ignore workclock -->
