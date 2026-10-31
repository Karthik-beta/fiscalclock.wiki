# ADR-0019: Cross-language conformance by comparing JSON output

The Rust, Python and JavaScript test suites load the same conformance vectors and compare JSON output, and CI checks that every binding returns the core's JSON byte for byte.

Last reviewed: 31 Oct 2026

## Status

**Accepted** on 31 Oct 2026 by maintainer decision. The approach comes from design principle 10 of the research proposal ("How results stay identical") and the gap analysis; the maintainer accepted it as a separate ADR, which the original ADR list did not have. **Built in 0.1.0.**

## Context

The project's promise is identical answers in every language. Comparing native objects across languages is hard: Python dataclasses, JavaScript objects and Rust types have different shapes. JSON is the common form. The proposal says floats serialise with shortest round-trip formatting and that error `code` and `path` must match exactly, with only the human `message` allowed to differ.

## Decision drivers

- Identity must be checkable mechanically, not by reading results.
- Test data must not come from the library under test ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md), "Correctness workflow").
- Every platform and runtime the packages support must be covered.

## Considered options

### Option 1: Separate test suites per language with their own expected values

Pros:

- Idiomatic tests in each language.

Cons:

- Expected values can drift between suites; nothing proves the packages agree.

### Option 2: Shared vectors, compared as native values in each language

Pros:

- One source of expected values.

Cons:

- Each suite converts differently, so two packages can pass while returning different JSON.

### Option 3: Shared vectors, plus a byte-for-byte comparison of the raw JSON (chosen)

Pros:

- Proves the bindings return exactly what the core returns, on every platform.
- The comparison is a plain `cmp` of transcript files.

Cons:

- Any change to the JSON output format, even key order, is a breaking change for every binding at once.

## Decision

Option 3. As built in 0.1.0:

- [`conformance/`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/README.md) holds the vectors in four groups (`oracle`, `cited`, `spec`, `errors`). Each vector names its source, and no expected result comes from fiscalclock. The `oracle` vectors come from standard-library Python generators that do not import fiscalclock.
- Each suite runs every case through the raw JSON API and writes a transcript. The CI job `identical-output` in [`ci.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/ci.yml) compares 14 transcripts (Rust; Python 3.10 and 3.14 on three operating systems plus 3.14t; Node.js 22 and 26 on three operating systems) with the Rust one.
- [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md) design rule 9: bindings return the core's JSON unchanged on their `*_json` methods.

The 0.1.0 spec is stricter than the proposal in two ways. API version 1 output contains no floating-point numbers, so float formatting does not arise yet. And `message` and `hint` are produced by the core, so they are identical too, though tests must not depend on their wording ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md)).

**Contradiction D5.** The proposal's executive summary names five oracles, while its oracle table lists seven (adding `fiscalyear` and the broadcast calendar). This ADR does not depend on the count; the [Testing-Strategy](Testing-Strategy) page lists which oracles back vectors in 0.1.0.

## Consequences

Good:

- A binding cannot drift without failing CI on the platform where it drifted.
- Users can submit their company's calendar as a vector with a cited source, and it tests every package.

Bad:

- Native-value conveniences (dataclasses, Temporal) are tested separately from the transcript comparison, by each binding's own API tests.
- Float output, when proration arrives, needs a formatting rule that every language reproduces exactly.

## Links

- [Testing-Strategy](Testing-Strategy), [Architecture](Architecture)
- [`conformance/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/conformance/README.md), [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md)
- Related: [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0017](ADR-0017-pure-deterministic-core)
