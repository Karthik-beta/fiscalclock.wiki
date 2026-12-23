# ADR-0051: The dbt package

The dbt package lives in `integrations/dbt/` of the main repository. The user exports the date dimension with a released fiscalclock as a dbt seed, and the package adds column types, tests and two macros over it. No calendar arithmetic is written in SQL or Jinja.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation)** on 23 Dec 2026: the maintainer delegated the 0.5 decisions. It targets 0.6.0 and answers the open dbt question in [ADR-0039](ADR-0039-interoperability-release-and-quality-track): where the package lives, who maintains it, and how its versions follow the core's.

## Context

0.6 ships a dbt package ([Roadmap](Roadmap), Phase 6). Gate G item 1: it installs with `dbt deps` from its tag, and on the DuckDB adapter in CI its table equals `dimension` for the NRF, Apple and Vishay vectors.

As of 23 Dec 2026:

- A git package needs a `dbt_project.yml`; it is at the repository root unless `packages.yml` names a `subdirectory` ([dbt docs](https://docs.getdbt.com/docs/build/packages)).
- A dbt Hub package is a GitHub repository with a `dbt_project.yml` and semantic-version releases, added by a pull request to `hub.json` ([hubcap](https://github.com/dbt-labs/hubcap/blob/main/README.md), [building packages](https://docs.getdbt.com/guides/building-packages)). The guide names the repository `dbt-<package-name>`. Neither page describes listing a subdirectory.
- dbt 1.12 and 2.0 are in active support, and 1.11's critical support ended on 18 Dec 2026 ([dbt versions](https://docs.getdbt.com/docs/dbt-versions/core)).
- The latest dbt-duckdb is [1.12.0](https://pypi.org/project/dbt-duckdb/1.12.0/).

## Decision drivers

- One implementation of the calendar arithmetic ([ADR-0002](ADR-0002-single-rust-core-with-thin-bindings)).
- No new repository or account for the first release.
- Works on any warehouse that dbt reaches, not only those that run Python.

## Considered options

### How the table gets its rows

#### Option 1: A seed exported by the user (chosen)

The user runs `fiscalclock dimension --format csv`, or `dimension_csv`, and commits the file as a seed.

Pros: no Python in the warehouse; works with any adapter that loads seeds; the rows are in version control, so a change to the calendar shows in a diff. Cons: the user re-exports when the definition changes or the range runs out; nothing checks that the seed is current; seed column types must be declared for text that looks like a number.

#### Option 2: A dbt Python model that calls the wheel

Pros: no export step; the definition and range are dbt variables. Cons: dbt runs Python models only on some platforms ([Python models](https://docs.getdbt.com/docs/build/python-models)), and the warehouse must be able to install the fiscalclock wheel, which differs per platform.

#### Option 3: Generate the rows in SQL or Jinja

Rejected: it reimplements the arithmetic.

### Where the package lives

#### Option A: `integrations/dbt/` in the main repository (chosen)

Pros: tested in the same pull requests as the rest; no new repository. Cons: users add `subdirectory`; no dbt Hub listing.

#### Option B: A `dbt-fiscalclock` repository

Pros: can be listed on the dbt Hub. Cons: a second repository with its own CI, releases and security settings.

## Decision

Option 1 and option A.

- The package is named `fiscalclock`. It has one view, `fiscalclock_dates`, over the seed `fiscalclock_dimension` (the variable `fiscalclock_seed` renames it), and the macros `join_dimension` and `period_filter`. It has no package dependencies.
- The model casts the fixed columns of `spec/api-v1.md` and the `label_` columns, and passes any other column through.
- The maintainer maintains it. Its version is the repository's release tag, and it is installed with `revision: vX.Y.Z` and `subdirectory: integrations/dbt`. The `version` in its `dbt_project.yml` is set by hand at a release.
- `require-dbt-version` is `>=1.12.0, <2.0.0`, what CI tests. dbt 2 is added when CI runs the package on it.
- CI installs hash-pinned `dbt-duckdb` and the released `fiscalclock`, builds the package, and compares the view with `dimension` value by value for the three vectors' definitions. The job runs when the package, those vectors, its requirements or the workflow change.

## Consequences

Good: the package is small and cannot disagree with the core, only be out of date.

Bad:

- Not on the dbt Hub. A listing needs the package at the root of its own public GitHub repository, `dbt-fiscalclock`, with semantic-version releases, a README, and a pull request adding it to hubcap's `hub.json`. The Roadmap's Phase 6 scope names the listing, so this stays open for 0.6.
- CI installs the package from a local path. The install from a tag, the first half of Gate G item 1, is checked by hand on the release tag.
- Only DuckDB is tested.
- Users of dbt 2 cannot install it yet.

## Links

- [Roadmap](Roadmap), [ADR-0039](ADR-0039-interoperability-release-and-quality-track), [ADR-0042](ADR-0042-dimension-columns-for-0-4), [ADR-0044](ADR-0044-command-line-interface-and-export-formats)
