# ADR-0014: Dual MIT / Apache-2.0 licence

fiscalclock is licensed under either the MIT licence or the Apache License 2.0, at the user's option, so that closed products can embed it.

Last reviewed: 31 Oct 2026

## Status

**Accepted** on 31 Oct 2026. Decided by the research documents: the research proposal ("Adoption and positioning"). **Applied in 0.1.0.**

## Context

The proposal wants fiscalclock to become the default fiscal calendar engine, including inside commercial reporting tools and BI products. It describes dual MIT / Apache-2.0 as "the Rust norm"; the research documents give no source for that claim, so it is **unverified**. It contrasts this with GPL alternatives such as retailcalendar, listed as GPL-3.0 on [PyPI](https://pypi.org/project/retailcalendar/), which it says cannot be embedded in closed products the same way.

## Decision drivers

- Allow embedding in closed-source products.
- Familiar terms for Rust, Python and JavaScript users.
- Allow contributions under clear terms.

## Considered options

### Option 1: MIT only

Pros:

- Short and widely understood.

Cons:

- No patent grant: the text of [`LICENSE-MIT`](https://github.com/Karthik-beta/fiscalclock/blob/main/LICENSE-MIT) does not mention patents.

### Option 2: Apache-2.0 only

Pros:

- An explicit patent grant (section 3 of [`LICENSE-APACHE`](https://github.com/Karthik-beta/fiscalclock/blob/main/LICENSE-APACHE)).

Cons:

- Users who want MIT's shorter terms have no choice. The research documents do not compare the two licences further.

### Option 3: Dual MIT / Apache-2.0, at the user's option (chosen)

Pros:

- Users pick the terms that suit them, including the Apache-2.0 patent grant when they want it.

Cons:

- Two licence files to keep in every package.

### Option 4: A copyleft licence (GPL-3.0 or LGPL)

Pros:

- Keeps derivative work open.

Cons:

- Blocks or complicates embedding in closed products, against the adoption goal.

## Decision

Option 3. As applied in 0.1.0:

- [`LICENSE-MIT`](https://github.com/Karthik-beta/fiscalclock/blob/main/LICENSE-MIT) and [`LICENSE-APACHE`](https://github.com/Karthik-beta/fiscalclock/blob/main/LICENSE-APACHE) at the root, with copies in each package.
- Every manifest declares `MIT OR Apache-2.0` ([`crates/core/Cargo.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/Cargo.toml), [`pyproject.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/pyproject.toml), [`package.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/package.json)).
- The CI job `consistency` checks that each package's licence copies match the root files.

## Consequences

Good:

- Closed and open projects can embed the library.

Bad:

- Contributions must be acceptable under both licences. [CONTRIBUTING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/CONTRIBUTING.md) states that a contribution is dual-licensed under both, as described in section 5 of the Apache-2.0 licence.
- Changing the licence later needs an ADR, and may need contributors' agreement; the research documents do not analyse this.

## Links

- [PDR](PDR)
- [README, Licence section](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md)
- Related: [ADR-0015](ADR-0015-scope-boundaries)

<!-- cspell:ignore retailcalendar -->
