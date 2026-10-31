# ADR-0026: Project name fiscalclock

The project, the Rust crate, the Python package and the npm package are all named `fiscalclock`.

Last reviewed: 31 Oct 2026

## Status

**Accepted** on 31 Oct 2026 under the maintainer's delegation; may be revisited. The research proposal left the name open ("Project name, checked and claimed on crates.io, PyPI and npm at once"), and the maintainer asked for the roadmap and 0.1.0 to be decided and built without them. **The name is used in every 0.1.0 manifest but not yet claimed on any registry**, because nothing has been published.

## Context

The proposal says to pick the name early, check it on crates.io, PyPI and npm together, and claim all three before announcing. It notes that `fiscal` is taken on crates.io and `fiscal-rs` is reserved. As of 31 Oct 2026:

- `fiscal` on crates.io is a Brazilian fiscal document library owned by another developer ([crates.io](https://crates.io/api/v1/crates/fiscal)).
- `fiscal-rs` is a reserved crate name owned by another developer ([crates.io](https://crates.io/api/v1/crates/fiscal-rs)).
- `fiscalclock` does not exist on crates.io, PyPI or npm: each registry's API returns a not-found response for it. These URLs are not linked because they return HTTP 404 until the name is claimed; the check is recorded on the [Evidence](Evidence) page.

The GitHub repository was already named `fiscalclock`, and the maintainer has a sibling project, workclock, which the proposal names as the home for business-day logic.

## Decision drivers

- The same name on all three registries, so users find every package.
- Free on all three at the time of the decision.
- Descriptive enough to find by searching for "fiscal".

## Considered options

### Option 1: `fiscal`

Pros:

- Shortest and most searchable.

Cons:

- Taken on crates.io as of 31 Oct 2026.

### Option 2: `fiscal-rs`

Pros:

- Conventional for a Rust project.

Cons:

- Reserved by someone else on crates.io as of 31 Oct 2026, and a `-rs` suffix is odd for Python and npm packages.

### Option 3: `fiscalclock` (chosen)

Pros:

- Free on all three registries as of 31 Oct 2026.
- Matches the existing repository name and pairs with workclock.

Cons:

- "clock" suggests time of day, which the library deliberately does not handle ([ADR-0006](ADR-0006-civil-dates-only)).
- Availability can change until the name is claimed.

### Option 4: Another name, such as one built around "calendar"

Pros:

- Could describe the library more literally.

Cons:

- No other candidate was checked on all three registries, so none can be compared on availability.

## Decision

Option 3. Every manifest uses `fiscalclock`: the crate in [`crates/core/Cargo.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/Cargo.toml), the Python project in [`pyproject.toml`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/python/pyproject.toml) and the npm package in [`package.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/bindings/js/package.json). The name is claimed by publishing 0.1.0, which needs the maintainer's explicit go.

## Consequences

Good:

- One name across the repository, the wiki and all packages.

Bad:

- Until 0.1.0 is published, someone else could take the name on any registry. Availability must be re-checked just before publishing.
- The registries' search pages may rank other "fiscal" packages first; this is not measured.

## Links

- [Home](Home), [Evidence](Evidence), [Roadmap](Roadmap)
- [README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md)
- Related: [ADR-0015](ADR-0015-scope-boundaries), [ADR-0025](ADR-0025-minimum-supported-versions)

<!-- cspell:ignore workclock -->
