# ADR-0011: PyO3 and maturin with abi3 plus free-threaded wheels

The Python package is a PyO3 extension built with maturin, shipped as one stable-ABI wheel per platform for CPython 3.10 and later plus a separate wheel for free-threaded CPython 3.14.

Last reviewed: 1 Nov 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: the research proposal ("Ecosystem bindings") and finding 7 of the gap analysis, which added the free-threaded wheels. **Built in 0.1.0**; the stable-ABI and free-threaded wheels were published to [PyPI](https://pypi.org/project/fiscalclock/) by release run [41227463510](https://github.com/Karthik-beta/fiscalclock/actions/runs/41227463510) on 31 Oct 2026.

## Context

The Python binding must load the Rust core ([ADR-0002](ADR-0002-single-rust-core-with-thin-bindings)). A wheel built against the CPython stable ABI (abi3) works on every later CPython version, which keeps the number of wheels small. But PEP 803 states: "The Stable ABI is currently not available for free-threaded builds." As of 31 Oct 2026 PEP 803 is Final (resolution 30 Mar 2026) and adds `abi3t`, a stable ABI for free-threaded builds, from Python 3.15 ([PEP 803](https://peps.python.org/pep-0803/)). So an abi3 wheel does not serve free-threaded 3.14 users.

The core has no global state and is immutable ([ADR-0017](ADR-0017-pure-deterministic-core)), so it is safe to call without the GIL, which is why the proposal wants free-threaded wheels at all.

## Decision drivers

- Wheels for every mainstream platform, so users never need a Rust toolchain.
- Free-threaded CPython supported from the start.
- As few wheels and build jobs as possible.

## Considered options

### Option 1: abi3 wheels only

Pros:

- One wheel per platform.

Cons:

- Free-threaded CPython 3.14 gets no wheel.

### Option 2: One wheel per CPython version

Pros:

- Works for every interpreter, including free-threaded ones.

Cons:

- A new wheel per platform for every CPython release; more jobs and a longer release.

### Option 3: abi3 wheels plus `cp314t` wheels, moving to `abi3t` once 3.15 is the floor (chosen)

Pros:

- Two wheels per platform cover regular CPython 3.10 and later and free-threaded 3.14.

Cons:

- Free-threaded CPython 3.15 and later have no wheel until `abi3t` is adopted. This is an inference from the release workflow, which builds only a 3.14 free-threaded wheel; those users fall back to the sdist and need a Rust toolchain. It is an open question whether to add `cp315t` wheels before the floor moves.

### Option 4: Wait for `abi3t`

Pros:

- Simplest build.

Cons:

- `abi3t` requires 3.15 as the minimum, which would drop CPython 3.10 to 3.14 ([ADR-0025](ADR-0025-minimum-supported-versions)).

## Decision

Option 3. As built in 0.1.0:

- [`bindings/python/Cargo.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/Cargo.toml) depends on PyO3 0.30 with a default `abi3` feature (`pyo3/abi3-py310`). Free-threaded wheels are built with `--no-default-features`.
- [`release.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/release.yml) builds both wheels with maturin 1.15.0 for seven targets: manylinux 2_28 and musllinux 1.2 on x86_64 and aarch64, macOS x86_64 and arm64, and Windows x64. That is 14 wheels plus an sdist.
- [`ci.yml`](https://github.com/Karthik-beta/fiscalclock/blob/main/.github/workflows/ci.yml) tests CPython 3.10 and 3.14 on Linux, macOS and Windows, and 3.14t on Linux.
- PyPI publishing uses trusted publishing through the `pypi` environment, which needs the maintainer's approval.

## Consequences

Good:

- Users on regular CPython 3.10 and later, and on free-threaded 3.14, install a prebuilt wheel.
- Moving to `abi3t` later is a build-flag change, because the core is already thread-safe.

Bad:

- Two wheel builds per platform double the wheel jobs.
- Free-threaded 3.15 users have no wheel in 0.1.0 (see Option 3).

## Links

- [Architecture](Architecture), [Evidence](Evidence)
- [`bindings/python/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/README.md), [`bindings/python/pyproject.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/pyproject.toml)
- [PEP 803](https://peps.python.org/pep-0803/)
- Related: [ADR-0002](ADR-0002-single-rust-core-with-thin-bindings), [ADR-0012](ADR-0012-arrow-pycapsule-bulk-path), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0025](ADR-0025-minimum-supported-versions)
