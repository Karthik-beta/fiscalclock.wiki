# ADR-0020: npm build with wasm-bindgen

The npm package compiles the Rust core to WebAssembly with wasm-bindgen used directly, without wasm-pack, and adds a hand-written TypeScript layer.

Last reviewed: 15 Nov 2026

## Status

**Accepted** on 31 Oct 2026 under the maintainer's delegation; may be revisited. The research proposal left this open ("npm build: wasm-bindgen alone, or NAPI-RS v3 with a WASM fallback"), and the maintainer asked for the roadmap and 0.1.0 to be decided and built without them. **Built in 0.1.0**; the tarball built by release run [41227463510](https://github.com/Karthik-beta/fiscalclock/actions/runs/41227463510) was published to [npm](https://www.npmjs.com/package/fiscalclock) with provenance on 31 Oct 2026, by run [41228585052](https://github.com/Karthik-beta/fiscalclock/actions/runs/41228585052) after a path fix to the publish command.

## Context

The npm package must run the Rust core in Node.js and, ideally, in browsers ([ADR-0002](ADR-0002-single-rust-core-with-thin-bindings)). The proposal and the gap analysis both flagged toolchain churn. The Rust project announced in July 2025 that it would retire the rustwasm GitHub organisation, move wasm-bindgen to a new organisation with new maintainers, and archive the other repositories ([Rust blog](https://blog.rust-lang.org/inside-rust/2025/07/21/sunsetting-the-rustwasm-github-org); paraphrased, because only a summary of the post was checked). The research documents say the organisation was archived in September 2025; the GitHub API records 25 Aug 2025 ([Evidence](Evidence)). As of 31 Oct 2026, wasm-bindgen lives at [wasm-bindgen/wasm-bindgen](https://github.com/wasm-bindgen/wasm-bindgen), and wasm-pack lives at [wasm-bindgen/wasm-pack](https://github.com/wasm-bindgen/wasm-pack) and is not archived, so the documents' concern that wasm-pack might be archived did not come true.

The proposal also considered NAPI-RS v3, which builds native Node.js binaries with a WebAssembly fallback from one codebase. Its [announcement post](https://napi.rs/blog/announce-v3) is dated 7 Jul 2025, but the fetched text does not say v3 was released, so **its release status was unverified as of 31 Oct 2026**.

## Decision drivers

- One artefact that works in Node.js and browsers.
- Few moving parts in the build, given the toolchain churn.
- Results identical to the other packages (no logic in JavaScript).
- A bundle-size budget in CI, which the proposal asks for (not yet set).

## Considered options

### Option 1: wasm-pack

Pros:

- One command builds the WebAssembly module and JavaScript glue.

Cons:

- Both research documents say not to depend on it, because its future was uncertain when they were written.
- Adds a layer over wasm-bindgen whose output the project would still need to post-process.

### Option 2: wasm-bindgen used directly, with a TypeScript layer (chosen)

Pros:

- One WebAssembly module serves Node.js and browsers.
- The build is a small script: compile to `wasm32-unknown-unknown`, run `wasm-bindgen-cli`, compile the TypeScript ([`build.mjs`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/scripts/build.mjs)).
- No native binaries per platform.

Cons:

- `wasm-bindgen-cli` must be exactly the same version as the `wasm-bindgen` crate, so both are pinned and must be upgraded together.
- WebAssembly startup and call overhead in Node.js is higher than a native add-on would have; this is expected, not measured.

### Option 3: NAPI-RS v3, native binaries with a WebAssembly fallback

Pros:

- Native speed in Node.js, and a fallback for other environments, from one codebase.

Cons:

- One native binary per platform to build, test and publish, like the Python wheels.
- Release status unverified as of 31 Oct 2026 (see Context).
- Two code paths (native and WebAssembly) whose outputs must both be proven identical.

## Decision

Option 2. As built in 0.1.0:

- [`bindings/js/Cargo.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/Cargo.toml) builds the crate `fiscalclock-wasm` as a `cdylib` and pins `wasm-bindgen = "=0.2.129"`; CI installs `wasm-bindgen-cli` 0.2.129 to match. As of 31 Oct 2026 the latest wasm-bindgen release is 0.2.130 ([crates.io](https://crates.io/api/v1/crates/wasm-bindgen)), so the pin is one release behind.
- The package is an ES module with TypeScript types. In Node.js it loads the WebAssembly module from disk; other environments fetch it relative to the module's URL ([npm README](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/README.md)).
- [`ci.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/ci.yml) builds and tests it on Node.js 22 and 26 on Linux, macOS and Windows, and its transcripts must match Rust's byte for byte ([ADR-0019](ADR-0019-cross-language-conformance-by-json)).
- [`release.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/release.yml) packs the tarball, smoke-tests it on Node.js 22, and publishes with `--provenance` through the `npm` environment, which needs the maintainer's approval.

## Consequences

Good:

- No dependency on wasm-pack and no per-platform native builds.
- The same module runs in browsers.

Bad:

- Node.js users get WebAssembly speed, not native speed. If benchmarks planned for 0.4 show this matters, NAPI-RS can be reconsidered in a new ADR.
- The bundle-size budget the proposal asks for is not yet in CI.
- The bulk path with `Int32Array` day numbers is planned for 0.4, not built.

## Links

- [Architecture](Architecture), [Evidence](Evidence), [Risks](Risks)
- [`bindings/js/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/README.md), [`bindings/js/package.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/package.json)
- Related: [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0006](ADR-0006-civil-dates-only), [ADR-0025](ADR-0025-minimum-supported-versions)

<!-- cspell:ignore NAPI rustwasm -->
