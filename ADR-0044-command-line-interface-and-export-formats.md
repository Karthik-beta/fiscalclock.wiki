# ADR-0044: Command-line interface and its export formats

A new crate, `fiscalclock-cli`, provides a `fiscalclock` command. Each subcommand runs one operation of the JSON API and prints its JSON unchanged. `dimension` can also export CSV, Parquet or SQL `INSERT` statements. Format names are file formats, not calendars, so design rule 1 does not apply to them. SQL output is portable and names no database product.

Last reviewed: 11 Dec 2026

## Status

**Accepted** on 11 Dec 2026 by the maintainer, as recommended in [issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174). Amended by the maintainer on 12 Dec 2026 to write SQL dates as text instead of `DATE` literals (see Option B), found while building [issue #178](https://github.com/Karthik-beta/fiscalclock/issues/178). It was proposed the same day and discussed on [issue #174](https://github.com/Karthik-beta/fiscalclock/issues/174), because the Design decisions category of Discussions does not exist yet. [Issue #178](https://github.com/Karthik-beta/fiscalclock/issues/178) builds it. The [Roadmap](Roadmap#phase-4-v04) asks for an ADR on the CLI's export formats and on how design rule 1 applies to format names.

## Context

- `cli/` is reserved for the command-line interface (0.4) and the MCP server (0.5). Both "will expose the same operations as the libraries, with the same names and the same JSON output" ([`cli/README.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/cli/README.md)). The MCP server will run through the npm and PyPI packages ([ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)).
- Design rule 1 forbids public names taken from an organisation, country, standard or calendar family. Design rule 9 requires bindings to return the core's JSON unchanged ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md)).
- `crates/core` has three dependencies, and adding one needs the maintainer's agreement. The CLI is a separate crate, so its dependencies do not reach library users.
- `dimension_csv` already defines the CSV: RFC 4180, a header row, `\n` line endings and a final newline ([`api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#dimension)). Gate E item 3 requires the CLI's CSV to equal it byte for byte for the NRF, Apple and Vishay vectors.
- As of 11 Dec 2026, crates.io lists:
  - `parquet` 60.2.0, from the Apache Arrow Rust project, under Apache-2.0, at 1,311,390 bytes packed ([crates.io API](https://crates.io/api/v1/crates/parquet/versions?per_page=1));
  - `clap` 4.6.10 as its latest stable version ([crates.io](https://crates.io/crates/clap)).
- Release files are built and attested in `build.yml`, with SBOMs ([RELEASING.md](https://github.com/Karthik-beta/fiscalclock/blob/main/RELEASING.md)).

## Decision drivers

- One command per operation, with the library's names and JSON, so documentation and agents learn one vocabulary.
- CSV identical to `dimension_csv`.
- No new dependency in `crates/core`, and every CLI dependency checked by `cargo-deny`.
- Output that loads into common SQL engines without naming any of them.
- Deterministic: no clock, no environment variables, no network.

## Considered options

### Option 1: No CLI until the MCP server in 0.5

- Pro: less to build in 0.4.
- Con: Gate E item 3 cannot be met, and people who do not write code have no way to make a calendar table.

### Option 2: A Python entry point (`python -m fiscalclock`)

- Pro: reuses the Python package.
- Con: needs Python. Its output would pass through a binding instead of coming straight from the core.

### Option 3 (chosen): A Rust binary crate in the workspace

- Pro: a single static binary per platform, built from the core directly.
- Pro: attested and given an SBOM by the existing release workflow.
- Con: a new crate to publish and new release files to build for four platforms.

### SQL dialects

**Option A: a `--dialect` flag with product names.**

- Pro: each target engine gets its best types.
- Con: product names in the interface, and each engine needs its own tests.

**Option B (chosen): one portable form.**

- It uses only `CREATE TABLE` (optional) and `INSERT INTO … VALUES` statements.
- Types are limited to `DATE`, `INTEGER`, `BOOLEAN` and `VARCHAR`.
- Dates are written as the text `'YYYY-MM-DD'`, booleans as `TRUE` and `FALSE`, and nulls as `NULL`. A database with a `DATE` column type, such as DuckDB, converts the text when it inserts it; SQLite stores it as text, its usual form for dates. (Amended on 12 Dec 2026: the first version wrote `DATE 'YYYY-MM-DD'`, which SQLite rejects as a syntax error, as SQLite 3.50.4 does for `INSERT INTO t VALUES (DATE '2024-02-04')`; that would have broken the requirement that the output loads into SQLite.)
- Pro: one output to test, loaded in CI into SQLite and DuckDB.
- Con: an engine that rejects one of these forms needs its own work later.

## Decision

Option 3 with SQL Option B.

- **Crate and command:** `cli/` holds the crate `fiscalclock-cli`, which builds the binary `fiscalclock`. Its version always equals the core's.
- **Usage:** `fiscalclock <operation> --definition <file or -> [--args <JSON>]`. The operation names are those of `spec/api-v1.md`. Output goes to stdout and is the core's JSON unchanged.
- **Exit codes:**
  - 0: success.
  - 1: the operation returned errors. The `{"errors":[…]}` JSON goes to stdout, so scripts read one stream.
  - 2: the command line itself is wrong. A message goes to stderr.
- **`dimension`:** also takes `--start`, `--end-exclusive` and `--format json|csv|parquet|sql`.
  - `csv` is `dimension_csv`'s output, byte for byte.
  - `parquet` writes one row group with the column order of `dimension`. Dates are `DATE` (days since 1970-01-01, 32-bit), integers are `INT32`, booleans are `BOOLEAN`, and labels are nullable UTF-8 strings.
  - `sql` writes portable statements (Option B) for the table named by `--table`, by default `fiscal_calendar`. The name must match `[A-Za-z_][A-Za-z0-9_]*`. `--create-table` adds the `CREATE TABLE` statement. Text is quoted with `'`, and a `'` inside text is doubled.
- **Design rule 1:** the rule names calendars, organisations and standards. `csv`, `parquet`, `sql` and `json` name file formats and stay. No flag, value or default names a database product.
- **Dependencies:** argument parsing uses `clap` and Parquet uses `parquet`. Both are listed in `deny.toml` and the SBOM, and neither is a dependency of `crates/core`. If the `parquet` review is not done in time, 0.4 ships `csv`, `json` and `sql`, and `parquet` follows in a 0.4.x release.
- **Determinism:** the CLI reads no environment variable and no clock, and makes no network call. It reads only the files named on its command line.
- **Distribution in 0.4:**
  - `cargo install fiscalclock-cli --locked`;
  - binaries for Linux x86_64 and arm64, macOS arm64 and Windows x86_64 on each GitHub release, built and attested in `build.yml` with an SBOM each.

  Shipping through npm and PyPI waits for the MCP server ([ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)).
- **Tests:**
  - CSV equals `dimension_csv` for every conformance vector with a `dimension` case.
  - The SQL output loads into SQLite and DuckDB, and the loaded rows equal the JSON rows, including labels that contain `'`.
  - Parquet read back with pyarrow equals the JSON rows.
  - A fuzz target covers the argument parser.

## Consequences

Good:

- A calendar table without writing code. It makes the first step towards the MCP server in 0.5, which can reuse the same command structure.
- Gate E item 3 becomes testable.

Bad:

- A fourth package to version, publish and support. Four platform binaries per release add build time and release files to verify.
- `parquet` brings a large dependency tree into the CLI. Its licences and advisories become part of what `cargo-deny` must keep passing.
- Engines that reject the portable SQL need their own work later.

## Links

- [Roadmap](Roadmap#phase-4-v04), [ADR-Index](ADR-Index), issues [#174](https://github.com/Karthik-beta/fiscalclock/issues/174) and [#178](https://github.com/Karthik-beta/fiscalclock/issues/178)
- Related: [ADR-0004](ADR-0004-calendar-as-data-no-presets), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages), [ADR-0017](ADR-0017-pure-deterministic-core), [ADR-0019](ADR-0019-cross-language-conformance-by-json), [ADR-0039](ADR-0039-interoperability-release-and-quality-track), [ADR-0042](ADR-0042-dimension-columns-for-0-4)
