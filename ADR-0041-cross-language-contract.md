# ADR-0041: Cross-language contract

fiscalclock gets a stable C ABI, `fiscalclock.h` at ABI version 1, in a new crate `crates/ffi`. It passes the strings of the existing JSON layer ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md), `fiscalclock::json`) across a C boundary, and every new language wraps it. Six languages ship before 1.0: C and C++, .NET, Java and Kotlin, Go, Ruby and PHP. R, Swift, Elixir and Dart come in 1.x releases. Every language replays one conformance stream, `conformance/cases.jsonl`, and must return the same bytes as Rust.

Last reviewed: 23 Dec 2026

## Status

**Accepted** on 11 Dec 2026 by the maintainer ([issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174)), with one amendment: the C ABI and the C and C++ package come in 0.5 instead of 0.4, and 0.4 keeps only the conformance stream and its checker, because 0.4 already adds a CLI and a JSON Schema and ABI version 1 cannot be withdrawn once published. The sections below include the amendment. Proposed on 9 Dec 2026. It changes gates on the [Roadmap](Roadmap), which needs an ADR ([ADR-0001](ADR-0001-record-architecture-decisions)). It adds to [ADR-0039](ADR-0039-interoperability-release-and-quality-track) and does not replace it: ADR-0039's phases, themes, quality track and gate items stay as they are, except Gate I's item 2, which this ADR widens from three registries to every registry the project uses.

Discussion: the Design decisions category of Discussions does not exist yet, and no issue is linked yet ([ADR-Index](ADR-Index#how-to-propose-a-new-adr)).

## Context

The maintainer wants the cross-language contract to be a first-class part of the project.

- fiscalclock ships a Rust crate, a Python package and an npm package. The Python and JavaScript bindings call the core's JSON API and return its JSON unchanged (design rule 9 in [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)).
- Gate B item 1 already requires that every conformance vector passes in all three and that they "return byte-identical JSON for every case" ([Roadmap](Roadmap#phase-1-v01), [ADR-0019](ADR-0019-cross-language-conformance-by-json)).
- More languages are wanted before 1.0. Each must return byte-identical JSON too, and each must stay a thin wrapper with no calendar logic of its own ([ADR-0002](ADR-0002-single-rust-core-with-thin-bindings)).
- Today each binding has its own bridge to the core: PyO3 for Python ([ADR-0011](ADR-0011-pyo3-maturin-abi3-and-free-threaded-wheels)) and wasm-bindgen for JavaScript ([ADR-0020](ADR-0020-npm-build-with-wasm-bindgen)). Neither bridge serves other languages.
- The conformance vectors are 454 files ([Testing-Strategy](Testing-Strategy)). Each existing suite has its own loader for them; a new language would need another.
- 1.0 freezes spec version 1 and API version 1 ([Roadmap](Roadmap#phase-9-v10)). A contract that other languages build on has to be frozen with them, or those languages break when it changes.
- Security rule 5 in AGENTS.md forbids long-lived registry tokens. As of 9 Dec 2026, NuGet ([Microsoft Learn](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing)) and RubyGems ([RubyGems guides](https://guides.rubygems.org/trusted-publishing/)) document trusted publishing from GitHub Actions with short-lived credentials. Maven Central's guides describe publishing with a Portal user token ([Sonatype](https://central.sonatype.org/publish/generate-portal-token/)) and require every file to be signed with GPG/PGP ([Sonatype](https://central.sonatype.org/publish/requirements/)); none of the publishing pages checked on 9 Dec 2026 describes trusted publishing.
- Security rule 3 forbids compiled or binary files in git.

## Decision drivers

- Every language returns the same bytes as Rust for every conformance case, as Gate B requires for the three existing packages.
- No binding reimplements a computation (design rule 9).
- One boundary to maintain, review and freeze, rather than one per language.
- `crates/core` keeps its dependencies and its design rules.
- No compiled binaries in this repository, and no long-lived secret beyond one that the maintainer approves.
- A language added later needs no change to the core.

## Considered options

### Option 1: Keep three packages until 1.0

Pros:

- No new crate, registries, CI jobs or secrets.
- Work before 1.0 stays on the themes ADR-0039 set.

Cons:

- Users of other languages must call the CLI or the WebAssembly build themselves, with no package and no conformance check.
- The JSON contract freezes at 1.0 without having been used from any language other than Rust, Python and JavaScript.

### Option 2: A separate native binding for each language

Each language uses its own bridge to Rust, as Python and JavaScript do now.

Pros:

- Each binding can follow the conventions of its language's tooling.
- No C header to design or freeze.

Cons:

- One bridge per language to build, review and keep in step with the core; six more before 1.0.
- Nothing shared guarantees that each bridge passes the JSON through unchanged.
- No single boundary to freeze at 1.0.

### Option 3: A C ABI that passes the JSON layer's strings (chosen)

Pros:

- One boundary for every new language; each language only converts strings and frees them.
- The boundary carries the same JSON as `fiscalclock::json`, so identical output follows from passing strings through unchanged.
- The ABI can be frozen at 1.0 with spec version 1.
- `crates/core` is unchanged apart from the new error code; the C exports live in `crates/ffi`.

Cons:

- Every call serialises and parses JSON, which costs time compared with native types.
- Memory crosses the boundary: a string not freed with `fiscalclock_string_free` leaks, and one freed twice is undefined behaviour in the caller.
- Native libraries must be built for every platform each package supports.
- Four more registries, and a signing key and token for one of them.

## Decision

Option 3.

### The C ABI

A new crate, `crates/ffi`, exports these C functions, declared in `fiscalclock.h`:

| Function | Returns |
| --- | --- |
| `fiscalclock_abi_version()` | The ABI version as `major << 16 \| minor`; ABI version 1.0 is `0x00010000` |
| `fiscalclock_version()` | A static string with the core's version; not freed by the caller |
| `fiscalclock_validate(definition)` | The validation result as JSON |
| `fiscalclock_calendar_new(definition, &errors)` | A calendar handle, or NULL with the errors as JSON in `errors` |
| `fiscalclock_calendar_call(calendar, op, args)` | The result of operation `op` on the calendar as JSON |
| `fiscalclock_call(definition, op, args)` | The result of operation `op` on a definition as JSON, without a handle |
| `fiscalclock_infer(args)` | The candidate definitions for known period ends as JSON ([ADR-0047](ADR-0047-describe-and-infer)); added on 23 Dec 2026, before ABI version 1 was released |
| `fiscalclock_calendar_free(calendar)` | Nothing; frees the handle |
| `fiscalclock_string_free(s)` | Nothing; frees a string the library returned |

Rules:

1. Every input and output is NUL-terminated UTF-8 JSON, as `fiscalclock::json` reads and writes it.
2. Every returned string, except the one from `fiscalclock_version`, belongs to the caller and is freed with `fiscalclock_string_free`.
3. Errors use the existing `{"errors":[...]}` shape ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error)).
4. Every export catches panics; no panic crosses the C boundary.
5. Calendar handles are immutable, and `Send` and `Sync`, so callers may share one across threads.
6. cbindgen generates the header, and CI fails if the checked-in header differs from the generated one.

### Error codes

- `INTERNAL` is added to the catalogue for a caught panic.
- A NULL pointer or invalid UTF-8 is `INVALID_ARGUMENT` with path `""`.
- Both are built through the core's own error type, with the usual `message`, `hint` and `details`.

### Conformance

- The vectors are flattened into one JSON Lines stream, `conformance/cases.jsonl`, which CI regenerates and checks against the committed file.
- Every language replays the stream and uploads a transcript.
- The identical-output job compares every transcript byte for byte with the Rust reference.

### Stability from 1.0

- The C ABI and spec version 1 freeze at 1.0.
- A new operation, optional field or error code is a minor change.
- Renaming or removing anything, or changing an output for the same input, waits for 2.0.
- Every language package carries the core's version number, and checks the ABI major version when it loads the library.

### Secrets

One scoped Maven Central signing key and one Portal token are allowed, as the only exception to the rule against long-lived registry secrets. They live in a protected GitHub release environment that needs the maintainer's approval to run. The exception exists because Maven Central has no trusted publishing (see [Context](#context)).

### Distribution

| Language | Where it ships | How it is published |
| --- | --- | --- |
| C and C++ | GitHub Releases | The release workflow, as for the existing artefacts |
| Go | A separate repository, `fiscalclock-go`, so that no compiled binaries enter this repository | From that repository |
| .NET | NuGet | Trusted publishing |
| Java and Kotlin | Maven Central | The signing key and Portal token above |
| Ruby | RubyGems | Trusted publishing |
| PHP | Packagist | Left to the 0.7 pull request (see below) |

Each package is built and tested on Linux (x86_64 and arm64), macOS (arm64) and Windows (x86_64).

### Releases

| Release | Added |
| --- | --- |
| 0.4 | `conformance/cases.jsonl` with one checker |
| 0.5 | The C ABI, the C and C++ package, Go and .NET |
| 0.6 | Java and Kotlin, and Ruby |
| 0.7 | PHP |
| 1.0 | The C ABI and the JSON contract frozen at version 1 |

### Gates

Each item below is added to its gate just before "All earlier gate checks still pass":

- **Gate E (0.4):** `conformance/cases.jsonl` is generated from the conformance vectors and checked in CI, and the Rust, Python and JavaScript suites replay it with identical bytes.
- **Gate F (0.5):** the C ABI passes the full conformance stream byte for byte from C, and its header is generated and checked in CI; the Go and .NET packages pass the full conformance stream byte for byte on Linux, macOS and Windows.
- **Gate G (0.6):** the Java, Kotlin and Ruby packages pass the full conformance stream byte for byte on Linux, macOS and Windows.
- **Gate H (0.7):** the PHP package passes the full conformance stream byte for byte on Linux, macOS and Windows.
- **Gate I (0.8):** item 2 becomes "A `1.0.0-rc` has been published to every registry the project uses, those of the bindings track included, with a fixed period for feedback", and a new item requires that every language passes the full conformance stream byte for byte.

## Consequences

Good:

- Every new language gets the same results as Rust, checked byte for byte on every pull request.
- Each binding stays a thin wrapper with no logic of its own.
- A language added after 1.0 needs only a wrapper and a replay of the stream.
- One conformance stream replaces a loader per suite for new languages.

Bad:

- About 12 more CI jobs, an estimate from the maintainer's plan.
- Four more registries to maintain: NuGet, Maven Central, RubyGems and Packagist.
- One long-lived secret, which security rule 5 otherwise forbids.
- A second repository, `fiscalclock-go`, whose releases must follow this one's.

Changes this ADR requires once it is accepted, each in its own pull request:

- `spec/api-v1.md`: `INTERNAL` in the error catalogue, and the path of `INVALID_ARGUMENT` for a NULL pointer or invalid UTF-8.
- AGENTS.md: `crates/ffi` in the repository map, the secrets exception in security rule 5, and the new groups in the check list; [RELEASING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/RELEASING.md) for the new registries and the protected environment.
- The ADR index's Release column and the [PDR](PDR) where they name the supported languages.

Decisions this ADR leaves open:

- The name of each package in its registry, which must follow design rule 1.
- The minimum supported version of each new language and its toolchain, which needs an amendment to [ADR-0025](ADR-0025-minimum-supported-versions).
- How the PHP package reaches Packagist with its native libraries, given security rule 3.
- Whether the existing Python and JavaScript bindings move to the C ABI.

## Links

- [Roadmap](Roadmap), [PDR](PDR), [Architecture](Architecture#cross-binding-identity), [ADR-Index](ADR-Index)
- Adds to [ADR-0039](ADR-0039-interoperability-release-and-quality-track)
- Related: [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0019](ADR-0019-cross-language-conformance-by-json), [ADR-0025](ADR-0025-minimum-supported-versions), [ADR-0040](ADR-0040-adversarial-testing-in-the-quality-track)

<!-- cspell:ignore cbindgen Sonatype Packagist Kotlin -->
