# Roadmap to 1.0: proposal

**Status: Research record, 8 Dec 2026.** [ADR-0039](ADR-0039-interoperability-release-and-quality-track), Accepted on 8 Dec 2026, adopted the [Adoption-first order](#adoption-first-order), and the [Roadmap](Roadmap) now follows it. The first draft's phase sections below are kept for their research and as the source of the 1.x drafts; they are not the plan. A change to a phase or gate needs an ADR ([ADR-0001](ADR-0001-record-architecture-decisions)); section [Decisions this needs](#decisions-this-needs) lists them. Where this page and the Roadmap disagree, the Roadmap holds until an ADR is accepted.

The aim is a library that does more than the tools in its space and is held to a higher, checkable quality bar. "More" and "higher" are claimed only where a gate measures them. The comparison stays narrow and defensible ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md), evidence rule 5).

## Contents

- [What the research found](#what-the-research-found)
- [Principles for the rest of 0.x](#principles-for-the-rest-of-0x)
- [Proposed phases](#proposed-phases)
- [Adoption-first order](#adoption-first-order)
- [The quality track](#the-quality-track)
- [Phase 4: v0.4, ranges and amounts](#phase-4-v04-ranges-and-amounts)
- [Phase 5: v0.5, comparisons](#phase-5-v05-comparisons)
- [Phase 6: v0.6, agent tooling](#phase-6-v06-agent-tooling)
- [Phase 7: v0.7, interoperability and reach](#phase-7-v07-interoperability-and-reach)
- [Phase 8: v0.8, where people already work](#phase-8-v08-where-people-already-work)
- [Phase 9: v0.9, finance workflows and the last format changes](#phase-9-v09-finance-workflows-and-the-last-format-changes)
- [Phase 10: v1.0, stability](#phase-10-v10-stability)
- [How we will know it helps](#how-we-will-know-it-helps)
- [What stays out](#what-stays-out)
- [Decisions this needs](#decisions-this-needs)
- [Sources](#sources)

## What the research found

The research was done on 8 Dec 2026 by reading registries, documentation and issue trackers. It updates [Analysis: the existing landscape](Analysis#the-existing-landscape), which is as of 31 Oct 2026. Items marked **unverified** come from search-result summaries, not from reading the page, and must be checked before they move to the Analysis or Evidence pages.

### Other libraries

No library found covers more than one calendar family with labels both ways, identical results across languages, or cited test vectors. The new finds since 31 Oct 2026:

| Library | Ecosystem | What it covers | Figure |
| --- | --- | --- | --- |
| [toolio-retail-calendar](https://github.com/holonk/retail-calendar-python) | Python | A port of npm `retail-calendar` 4.1.2: 4-5-4, 4-4-5 and 5-4-4 calendars. 1.0.1 released on 2 Dec 2026. | 0 stars as of 8 Dec 2026 |
| [merch_calendar](https://rubygems.org/gems/merch_calendar) | Ruby | A 4-5-4 retail calendar. Last release 1.0.1, 15 Dec 2017. | 115,176 downloads in total ([API](https://rubygems.org/api/v1/gems/merch_calendar.json)) |
| [RetailCalendar](https://www.nuget.org/packages/RetailCalendar) | .NET | Extension methods for the NRF 4-5-4 calendar; repository last pushed on 18 Aug 2021. | 4,194 downloads in total ([NuGet search](https://azuresearch-usnc.nuget.org/query?q=retailcalendar)) |
| [Fiscal445CalendarLib](https://www.nuget.org/packages/Fiscal445CalendarLib) | .NET | A 4-4-5 calendar; little documented. | 2,378 downloads in total |
| Start-month fiscal-year packages: `fiscali`, `fiscal` (Ruby); `fy-quarter`, `get-fiscal-year` and others ([npm search](https://registry.npmjs.org/-/v1/search?text=fiscal+year)) | Ruby, JavaScript | A fiscal year that starts on the first of a month, and its quarters; no 52/53-week years. | `fiscali` 769,862 downloads in total |

A [crates.io search for "fiscal"](https://crates.io/api/v1/crates?q=fiscal) still finds no other fiscal calendar engine in Rust as of 8 Dec 2026.

Changes to tools already on the Analysis page, as of 8 Dec 2026:

- `fiscalyear` is still 0.4.0 (17 Feb 2022). It had 261,892 downloads in the last month ([pypistats](https://pypistats.org/api/packages/fiscalyear/recent)).
- npm `retail-calendar` is still 4.1.2. It had 16,936 downloads from 7 Nov to 6 Dec 2026 ([npm API](https://api.npmjs.org/downloads/point/last-month/retail-calendar)).
- [Power BI calendar-based time intelligence](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence) is still labelled "(preview)".

### What users ask for

These needs recur in issue trackers and on Stack Overflow, roughly in order of how often they appear. Counts are small, so the order is a reading, not a measurement.

1. **The fiscal week number of a date.** fiscalyear [#10](https://github.com/adamjstewart/fiscalyear/issues/10) (open since 2020). Stack Overflow [2770290](https://stackoverflow.com/questions/2770290) and [30876667](https://stackoverflow.com/questions/30876667). fiscalclock has had it since 0.1.0.
2. **A 4-4-5 or 4-5-4 calendar, including the week of a month or quarter.** fiscalyear [#1](https://github.com/adamjstewart/fiscalyear/issues/1); Stack Overflow [7015724](https://stackoverflow.com/questions/7015724) and [49368843](https://stackoverflow.com/questions/49368843); retail-calendar [#29](https://github.com/holonk/retail-calendar/issues/29) (week of quarter miscalculated). fiscalclock has the calendar, but its dimension has **no week-of-quarter or week-of-period column**.
3. **A date table in SQL or dbt.** Stack Overflow [45084425](https://stackoverflow.com/questions/45084425) (T-SQL) and [77628738](https://stackoverflow.com/questions/77628738) (dbt and Snowflake).
4. **Where the 53rd week falls.** ThreeTen-Extra [#201](https://github.com/ThreeTen/threeten-extra/issues/201); retail-calendar [#54](https://github.com/holonk/retail-calendar/issues/54) and related issues.
5. **Several calendars in one program.** fiscalyear [#6](https://github.com/adamjstewart/fiscalyear/issues/6) and #3.
6. **Edge cases at month ends and leap days.** fiscalyear [#20](https://github.com/adamjstewart/fiscalyear/issues/20) and #8.
7. **Converting between fiscal and calendar years.** fiscalyear [#31](https://github.com/adamjstewart/fiscalyear/issues/31).

### What BI tools, warehouses and ERPs expect

- **Power BI** reads a calendar from metadata on a table whose columns are mapped to categories, including Week, Week of Year and Month of Year ([Learn](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence)). Its week functions, such as [`TOTALWTD`](https://learn.microsoft.com/en-us/dax/totalwtd-function-dax), work only with such a calendar. Shifts take an explicit end-of-period behaviour.
- **Looker** custom calendars read a calendar table and need `prev_week_num` and `prev_day_num` columns for period-over-period comparison when a year is not 52 weeks ([Looker docs](https://docs.cloud.google.com/looker/docs/2616/custom-calendars?hl=en)).
- **dbt MetricFlow** maps custom granularities such as a fiscal year to columns of a time spine that the user computes ([dbt docs](https://docs.getdbt.com/docs/build/metricflow-time-spine)); it is in public preview as of 8 Dec 2026.
- **Tableau** has only a fiscal year start month ([Tableau help](https://help.tableau.com/current/pro/desktop/en-us/dates_fiscal.htm)); **Looker** has `fiscal_month_offset` ([reference](https://docs.cloud.google.com/looker/docs/reference/param-model-fiscal-month-offset)).
- **ERPs** (unverified beyond SAP): SAP allows up to four special periods and year-dependent period ends ([SAP Learning](https://learning.sap.com/courses/maintaining-financial-accounting-core-settings/managing-fiscal-year-variants)). Oracle Fusion has adjusting periods that may overlap ([Oracle docs](https://docs.oracle.com/en/cloud/saas/financials/23d/faigl/accounting-calendar-options.html)). NetSuite offers a 4-4-5 layout ([NetSuite help](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_N1446183.html)). Dynamics 365 has opening, operating and closing periods ([Learn](https://learn.microsoft.com/en-us/training/modules/create-fiscal-calendars-years-periods-dyn365-finance/6-periods)).
- **Proration:** billing tools offer daily, 30/360 and whole-month bases (unverified: [Chargebee](https://www.chargebee.com/docs/revrec/revenue-recognition/ratable-revenue-recognition)). ISDA separates several 30/360 variants ([ISDA](https://www.isda.org/2008/12/22/30-360-day-count-conventions); the primary 2006 Definitions text is not yet read).

The finding that matters most: **every BI tool consumes a calendar table it cannot build.** fiscalclock already builds one (`dimension`). The largest gain for the least new logic is making that table carry what each tool needs, and exporting it in each tool's shape.

### What the best date libraries do for quality

- [jiff](https://github.com/BurntSushi/jiff) has a written MSRV policy (the minimum supported Rust version is not raised within a year and only in minor releases). Its [comparison page](https://github.com/BurntSushi/jiff/blob/master/COMPARE.md) pins each compared version, says it is written by jiff's author, and runs its code examples as tests.
- [Temporal](https://github.com/tc39/proposal-temporal) is checked by [test262](https://github.com/tc39/test262), a shared suite that every engine runs.
- [whenever](https://github.com/ariebovenberg/whenever) keeps deprecated names working until 1.0 and explains each break in its changelog.

fiscalclock already has what most of these have, and more: conformance vectors from cited sources, byte-identical output across three languages, a day-walking reference, property tests, and 24 CPU hours of fuzzing. Its repository has none of the following as of 8 Dec 2026:

- an API-compatibility check (cargo-semver-checks);
- mutation testing (cargo-mutants);
- dependency policy (cargo-deny);
- OpenSSF Scorecard;
- benchmarks;
- a bundle-size budget.

### What makes libraries like this widely used

A second round of research on 8 Dec 2026 looked at how comparable libraries grew, where people with this problem ask for help, where fiscalclock could run, and what users need that the plan above still misses. Monthly download figures are the trailing 30 days as of 8 Dec 2026, from [pypistats](https://pypistats.org/api/packages/holidays/recent) and the [npm downloads API](https://api.npmjs.org/downloads/point/last-month/date-fns).

**Most volume comes from being a dependency of a bigger tool.**

| Library | Monthly downloads | Pulled in by |
| --- | --- | --- |
| python-dateutil | 1.21 billion | [pandas](https://github.com/pandas-dev/pandas/blob/main/pyproject.toml) |
| pendulum | 57.9 million | [Apache Airflow](https://github.com/apache/airflow/blob/main/airflow-core/pyproject.toml) |
| holidays | 31.1 million | [Prophet](https://github.com/facebook/prophet/blob/main/python/pyproject.toml) and Home Assistant's [workday integration](https://github.com/home-assistant/core/blob/dev/homeassistant/components/workday/manifest.json) |

**For libraries built on data, the contribution model matters.** [holidays](https://github.com/vacanza/holidays/blob/dev/CONTRIBUTING.md) requires a cited source for every date change, one test file per country, and full test coverage. As of 8 Dec 2026 it has 31.1 million downloads a month; [workalendar](https://pypi.org/pypi/workalendar/json), with no release since 1 Jan 2023, has 1.08 million. That the contribution model caused the difference is a reading, not a measured fact.

**Reusing other projects' data grows coverage cheaply.** [pandas-market-calendars](https://github.com/rsheftel/pandas_market_calendars/blob/master/README.rst) added "over 50 calendars" by mirroring exchange_calendars.

What does not transfer: holidays' convenience comes from presets in the package (design rule 1 forbids them), and its biggest hosts need holidays and business days (out of scope).

### Where people look for help

- **Demand is real but small and scattered.** Stack Overflow phrase searches, through the [Stack Exchange API](https://api.stackexchange.com/2.3/search/advanced?q=%22fiscal+week%22&site=stackoverflow&filter=total) on 8 Dec 2026, give about 1,025 questions for "fiscal year", 110 for "fiscal week" and 78 for "fiscal calendar". The two most-viewed are about computing a fiscal year in SQL Server: [1771995](https://stackoverflow.com/questions/1771995) (119,627 views) and [20554611](https://stackoverflow.com/questions/20554611) (80,930).
- **Today's answers are hand-written per tool:**
  - DAX patterns such as [daxpatterns.com's week-related calculations](https://daxpatterns.com/week-related-calculations/);
  - a [2018 dbt and SQL article](https://calogica.com/sql/dbt/2018/11/15/retail-calendar-in-sql.html) for 4-5-4 calendars;
  - [dbt-date](https://github.com/calogica/dbt-date), which says it "is no longer actively supported";
  - a Python package, [fiscal-calendar](https://pypi.org/project/fiscal-calendar), last released on 30 Nov 2023.
- **No content was found** for a 4-4-5 calendar with 53-week handling in dbt, for choosing where the 53rd week goes, or for parsing labels such as "FY26 Q3".
- **Listing rules exist and can be met:**
  - [awesome-rust](https://github.com/rust-unofficial/awesome-rust/blob/main/CONTRIBUTING.md) needs 50 stars or 2,000 crates.io downloads.
  - [awesome-python](https://github.com/vinta/awesome-python/blob/master/CONTRIBUTING.md) needs production-ready software and evidence of adoption.
  - The [MCP registry](https://modelcontextprotocol.io/registry/quickstart) lists servers published to npm or PyPI.

### Where it could run

| Integration | How | Can it run fiscalclock's own code? | Effort |
| --- | --- | --- | --- |
| [DuckDB community extension](https://duckdb.org/community_extensions/development.html) | `INSTALL … FROM community`; a [Rust template](https://github.com/duckdb/extension-template-rs) exists but says community support is "Coming soon" | Yes, the Rust core | M |
| [dbt package](https://docs.getdbt.com/docs/build/packages) | Listed on the dbt Hub by a pull request to [hubcap](https://github.com/dbt-labs/hubcap) | Not in SQL; it ships tables or macros generated by fiscalclock | S–M |
| [Snowflake Python UDF](https://docs.snowflake.com/en/developer-guide/udf/python/udf-python-packages) | Packages from PyPI, including compiled wheels | Yes, the existing wheel | S |
| [Databricks UDFs](https://docs.databricks.com/aws/en/udf/python) and [Fabric notebooks](https://learn.microsoft.com/en-us/fabric/data-engineering/library-management) | `%pip install` or a custom wheel | Yes, the existing wheel | S |
| [conda-forge](https://conda-forge.org/docs/maintainer/adding_pkgs/) | A recipe in `staged-recipes` | Yes, built from source | S–M |
| [Python in Excel](https://support.microsoft.com/en-us/office/open-source-libraries-and-python-in-excel-c817c897-41db-40a1-b9f3-d5ffe6d1bf3e) | A fixed list of libraries | No: custom packages cannot be added | Blocked |
| Managed Postgres through [pg_tle](https://github.com/aws/pg_tle) | Trusted languages only | No: it would need a second implementation, which design rule 9 forbids | Not planned |

### What users still need

These needs are outside the current plan, and each fits the scope rules:

- **Checking a dataset's periods against a calendar.** XBRL US's rule [DQC_0006](https://xbrl.us/dqc_0006) already checks reported fiscal periods against loose day-count bands; a definition can check them exactly.
- **Aligning fiscal periods to calendar quarters.** The SEC's frames API groups facts "by the dates that best align with a calendar quarter or year", with durations of 91 days ± 30 for a quarter ([SEC](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)).
- **Consolidating entities whose year ends differ.** IFRS 10 allows a difference of no more than three months ([IFRS 10](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs10.html), paragraph B92; only this fragment has been read).
- **Seeing what changes between two versions of a definition.** No direct demand was found; the registry's own review needs it.

Government years in non-Gregorian calendars, such as Nepal's and Iran's, can already be written as table years with their Gregorian dates. A guide is enough for now; no conversion is planned.

## Principles for the rest of 0.x

1. **Feed the tools people already use.** Every BI tool reads a calendar table, so the dimension and its exports come before new calendar shapes.
2. **Quality is a track, not a phase.** Each check is added once and then runs on every later release, as the gates already require ("all earlier gate checks still pass").
3. **Prove "better" narrowly.** A public comparison page pins versions, links each claim to a runnable script, and lists what the other tools do that fiscalclock does not.
4. **No new calendar shapes without a cited calendar.** The deferred features stay deferred until someone brings a filing (ADR-0035, ADR-0036, ADR-0038).
5. **Keep the core small.** Exports and imports live in the CLI or a separate package, not in `crates/core`. The core keeps its three dependencies.
6. **Go where users already work.** Volume comes from being part of tools people already run. Every integration calls the core, so every place gives the same answer.
7. **Let contributors own the data, under evidence rules.** The registry grows like holidays: a cited source and a test for every entry.

## Proposed phases

The current Roadmap has 0.4, 0.5, 0.6 and then 1.0. This proposal keeps those themes and inserts three releases:

- **0.7, interoperability and reach**;
- **0.8, where people already work**;
- **0.9, finance workflows and the last format changes**.

0.6 then stays about agents, and 1.0 only freezes what 0.9 settled. The proposal also adds a **quality track** that starts now and adds checks with each release.

That was the first draft's order. On review, the maintainer's aim is more downloads and more people and agents adopting the library, and section [Adoption-first order](#adoption-first-order) proposes a different order for that aim. The phase sections below keep the first draft's numbering; the Adoption-first section says where each of their items moves.

| Phase | Release | Theme | Gate | Change from the Roadmap |
| --- | --- | --- | --- | --- |
| Track | every release | Quality: API, supply chain, mutation, benchmarks | Each check, once added, is a gate item for every later release | New |
| 4 | 0.4.0 | Ranges and amounts, and a richer dimension | E | Adds dimension columns, benchmarks in CI, and mutation testing |
| 5 | 0.5.0 | Comparisons: comparable, equivalent day, map, prior-period keys | F | Adds prior-period dimension columns and proofs with Kani |
| 6 | 0.6.0 | Agent tooling: CLI, MCP, describe, infer, schema, registry | G | Unchanged in scope; moves the pandas accessor and `fiscalyear` module to 0.7 |
| 7 | 0.7.0 | Interoperability and reach: BI exports, ERP imports, dataframe and runtime reach | H (new) | New phase |
| 8 | 0.8.0 | Where people already work: dbt package, DuckDB extension, warehouse recipes, conda-forge, the registry opened to contributors, guides | I (new) | New phase |
| 9 | 0.9.0 | Finance workflows: period checks, calendar-quarter alignment, consolidation lag, definition diff; then the 1.0 API review | J (new) | New phase |
| 10 | 1.0.0 | Stability: freeze, second implementation, documentation, review, release candidates | none | Renumbered from Phase 7; adds release candidates and a support policy |

## Adoption-first order

**Status: Accepted, 8 Dec 2026.** This is the order that [ADR-0039](ADR-0039-interoperability-release-and-quality-track) proposes. The maintainer's aim for the rest of 0.x is more downloads, and more people and AI agents adopting the library.

### Where adoption stands

As of 8 Dec 2026:

| Measure | Value | Source |
| --- | --- | --- |
| PyPI downloads, last 30 days | 1,316 | [pypistats](https://pypistats.org/api/packages/fiscalclock/recent) |
| npm downloads, 7 Nov to 6 Dec 2026 | 556 | [npm API](https://api.npmjs.org/downloads/point/last-month/fiscalclock) |
| crates.io downloads, all time | 116 | [crates.io API](https://crates.io/api/v1/crates/fiscalclock) |
| GitHub stars and forks | 0 and 0 | [repository](https://github.com/Karthik-beta/fiscalclock) |

Registry counts include mirrors and CI installs, so how many of these downloads are people is not known. For comparison, `fiscalyear` had 261,892 PyPI downloads and npm `retail-calendar` 16,936 in a similar window ([What the research found](#other-libraries)). People need this; they are not finding fiscalclock.

### What the first draft's order costs

1. **The agent tooling comes third.** The CLI, MCP server, `describe`, `infer` and the registry wait behind ranges, proration and comparisons, which serve people who already use the library. The website already builds `llms.txt` and Markdown copies of its pages (`website/src/agents/`), so that item of 0.6 is done.
2. **Every user must write a definition before the first result.** Design rule 1 rightly forbids presets. What makes up for them is the registry and `infer` (give it the period end dates from a filing, get a definition), and the first draft places them late.
3. **The `fiscalyear` compatibility module moves later, to 0.7.** It is the plainest migration path from the most downloaded tool in the space.
4. **1.0 waits on things the project does not control.** Gates H to J include DuckDB's Rust template ("Coming soon"), loading exports into Power BI, SEC frames samples and a consolidation filing not yet found. Finance and enterprise teams often hold back from 0.x libraries, so each further 0.x release delays the users most likely to adopt.

### Proposed order

| Phase | Release | Theme | Scope | Gate |
| --- | --- | --- | --- | --- |
| 4 | 0.4.0 | The calendar table everywhere | The new dimension columns (`*_seq`, `week_of_quarter`, `week_of_period`, `period_of_quarter`, lengths); range operations (period-to-date, overlapping, trailing N); the JSON Schema; the CLI, first with `dimension` exported as CSV, Parquet and SQL `INSERT` statements; the quick quality checks | E |
| 5 | 0.5.0 | Agents and discovery | The MCP server, listed in the [MCP registry](https://modelcontextprotocol.io/registry/quickstart); `describe` and `infer`; the JSON Schema at a versioned URL; the registry, seeded from the cited definitions already in `conformance/` and `docs/examples/`; a usage guide written for coding agents; the `fiscalyear` compatibility module | F |
| 6 | 0.6.0 | Where people already work | The dbt package and its 53rd-week guide; Snowflake, Databricks and Fabric recipes; conda-forge; the pandas accessor; the registry opened to contributors; the guides of the first draft's 0.8; the comparison page | G |
| 7 | 0.7.0 | Comparisons and amounts | `comparable`, `equivalent_day`, `map`, prior-period columns and the shift end-of-period rule; `split` and `allocate` with the 30/360 decision; bulk paths and benchmarks | H |
| 8 | 0.8.0 | The 1.0 API review | Every public item kept, renamed or removed; deprecated items removed; then `1.0.0-rc` on all three registries. After 0.8.0 the format and API change only to fix a defect | I |
| 9 | 1.0.0 | Stability | As the first draft's Phase 10 | none |
| after 1.0 | 1.x | Additions that need no format change | `check`, alignment to calendar quarters, consolidation lag and `diff`; BI exports that must load into a tool to pass; ERP imports; the DuckDB extension; Polars; wider wheels and runtimes; the standalone conformance suite | per release |

Whether "a usage guide written for coding agents" should take the form of an Agent Skill or another format is not yet checked; the 0.5 ADR decides it.

### Gates

Each gate keeps "All earlier gate checks still pass" as its last item.

- **Gate E (0.4):** oracle vectors for every new dimension column and range operation; every conformance vector's definition validates against the generated JSON Schema; the CLI's CSV export equals `dimension` byte for byte for the NRF, Apple and Vishay vectors; cargo-semver-checks, cargo-deny, Scorecard, the npm size budget and the benchmark job run in CI.
- **Gate F (0.5):** the first draft's Gate G items 1 to 3; every registry entry has a cited source and passes its own vectors; the `fiscalyear` module reproduces the examples in `fiscalyear` 0.4.0's documentation, with each difference listed and explained.
- **Gate G (0.6):** the first draft's Gate I items 1, 3 and 4; every claim on the comparison page is reproduced by a script that the docs workflow runs.
- **Gate H (0.7):** the first draft's Gate E items 1 and 2 and Gate F items 1 to 3; a fuzz run of at least 24 CPU hours over the release's parsers.
- **Gate I (0.8):** the first draft's Gate J item 5, and at least one `1.0.0-rc` published with a fixed period for feedback.

cargo-mutants and Kani still run, weekly or on release candidates, but they are not gate items: surviving mutants and failed proofs become issues. The first draft's Gate H, Gate I item 2 and Gate J items 1 to 4 move to the 1.x releases that ship those features.

### Trade-offs

- The format is frozen before it meets ERP period tables and BI calendar metadata through imports and exports. A gap found afterwards can be fixed only by an additive field or by spec version 2. Table years and special periods already represent SAP-style period tables, which lowers the risk without removing it.
- Proration and comparisons, which the current Roadmap promises next, wait two releases.
- The registry and `infer` arrive before the contributor tooling, so early registry entries are the maintainer's own.

### Not in any release

These are steps for the maintainer, outside the gates:

- Answer the two most-viewed questions about fiscal years in SQL Server ([1771995](https://stackoverflow.com/questions/1771995) and [20554611](https://stackoverflow.com/questions/20554611)) with the dimension export, disclosing authorship.
- Post about 0.5.0 in a data-engineering community once agents and `infer` work.
- Rename the GitHub milestones: as of 8 Dec 2026, "Phase 4: v0.4" still describes agent tooling.
- Record the four measures in [How we will know it helps](#how-we-will-know-it-helps) at each release, starting from the table above.

## The quality track

Each item is added in the release shown and stays a check for every later release. Effort is S (under a day), M (days) or L (weeks).

| Item | What it checks | How CI checks it | Release | Effort |
| --- | --- | --- | --- | --- |
| [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks) | The Rust API does not break without a minor version bump | Runs on every pull request against the last release | 0.4 | S |
| Written policies | MSRV policy (jiff's model), deprecation policy, and a 0.x stability promise covering the definition format, error codes and JSON keys | A docs page; the existing Rust 1.85 job enforces the MSRV | 0.4 | S |
| [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) | Advisories, licences, banned crates and sources for every crate in `Cargo.lock` | `cargo deny check` on every pull request | 0.4 | S |
| [OpenSSF Scorecard](https://github.com/ossf/scorecard) and the [Best Practices badge](https://www.bestpractices.dev/en/criteria/0) | Pinned actions, token permissions, fuzzing, security policy and other repository practices | The Scorecard action weekly; the badge at the "passing" level | 0.4 | S |
| [cargo-mutants](https://mutants.rs/) | That the tests catch an inserted bug in `crates/core`, such as an off-by-one in a boundary | Weekly run; surviving mutants are triaged into tests or recorded as equivalent | 0.4 | M |
| Benchmarks | Single-date latency and million-date throughput per binding (NFR-008) | A benchmark job on every pull request that reports changes; no numeric target until a baseline exists | 0.4 | M |
| npm size budget ([size-limit](https://github.com/ai/size-limit)) | The `.wasm` and JavaScript size (NFR-009) | Fails when a set limit is passed; the first limit is the 0.4.0 size plus a margin | 0.4 | S |
| [Kani](https://github.com/model-checking/kani) proofs | No overflow or panic in the date arithmetic for every date in the supported range | Harnesses for `Date` arithmetic and year-boundary functions | 0.5 | M–L |
| Fuzzing per release | The 24 CPU hours of Gate D, repeated for each release's parsers | `fuzz.yml` run on the release candidate, logged in `fuzz/README.md` | 0.5 | S |
| Comparison page | Claims against other tools, each with a pinned version and a runnable script in `research/verification/` | The docs workflow runs the scripts | 0.6 | M |
| Standalone conformance suite | The vectors published as a versioned suite that another implementation can run, as test262 is for Temporal | A release artefact with its own version and a README | 0.7 | S |
| Reproducible builds and the SLSA level | That a released artefact can be rebuilt from its tag, and which [SLSA](https://slsa.dev/spec/v1.0/levels) build level the release reaches | Research first; not verified in this round | 1.0 | M–L |

## Phase 4: v0.4, ranges and amounts

Scope, as on the Roadmap:

- Range operations (FR-050): periods overlapping a range, period-to-date ranges (YTD, QTD, PTD) and trailing N periods.
- `split` with a required basis and `allocate` by largest remainder (FR-051, FR-052).
- Bulk paths (FR-085): the Arrow PyCapsule Interface in Python, typed arrays in JavaScript, optional `chrono`, `jiff` and `time` conversions in Rust.
- Benchmarks (NFR-008), and the JSON Schema generated from the Rust types ([ADR-0009](ADR-0009-json-schema-from-rust-types)).

Proposed additions:

1. **Dimension columns that BI tools need**, in answer to user needs 1 to 3:
   - `week_of_quarter` and `week_of_period`;
   - `period_of_quarter`;
   - a running number for each level across years (`year_seq`, `quarter_seq`, `period_seq`, `week_seq`), so that "the period before" is a subtraction in SQL;
   - `days_in_year`, `days_in_quarter`, `days_in_period`, `weeks_in_year`.

   Each column needs its definition in `spec/api-v1.md` and oracle vectors. Adding columns changes the output of an operation, so it needs an ADR.
2. **The 30/360 basis named exactly.** FR-051 lists `days_30_360`. Before building it, read the primary ISDA text and decide which variants (30/360 Bond Basis, 30E/360, 30E/360 ISDA) the basis names, and say so in ADR-0016's amendment.
3. **Quality track items** for 0.4, above.

**Gate E (proposed):**

1. Proration properties pass in every binding: shares sum to exactly 1, and allocated amounts sum to the input.
2. Every 30/360 variant offered reproduces a cited worked example.
3. cargo-semver-checks, cargo-deny, Scorecard, size-limit and the benchmark job run in CI. The first mutation run is triaged: every surviving mutant in `crates/core` is either killed by a new test or recorded as equivalent with a reason.
4. Every conformance vector's definition validates against the generated JSON Schema.
5. All earlier gate checks still pass.

## Phase 5: v0.5, comparisons

Scope, as on the Roadmap:

- `comparable`, with fiscal, truncated and restated modes and a stated target year (FR-060).
- `equivalent_day` with a required mode (FR-061).
- Cross-calendar `map` (FR-062).

Proposed additions:

1. **Prior-period keys in the dimension**: for each day, the equivalent day and period a year earlier under a mode the caller names. Looker needs these for period-over-period comparison when a year is not 52 weeks. `dimension` gains a required argument only when these columns are asked for, so there is no silent default (design rule 10).
2. **Shift with an end-of-period behaviour.** Shifting a day by periods needs a named rule for a day that has no counterpart, such as the 29th of a 28-day period. Power BI names such behaviours (`precise`, `endaligned` and others). fiscalclock would name its own, required, with no default.
3. **Fiscal year to calendar year conversion** (user need 7) as a cookbook recipe built on `years` and `locate`, not a new operation, unless the recipe shows a gap.
4. **Kani proofs** and a fuzz run over the new operations (quality track).

**Gate F (proposed):** the Roadmap's items 1 to 4, plus:

- The prior-period columns agree with `equivalent_day` for every day of the NRF vectors.
- The Kani harnesses pass in CI.

## Phase 6: v0.6, agent tooling

Scope, unchanged from the Roadmap:

- The CLI and the MCP server.
- `describe` and `infer`.
- The JSON Schema at a versioned URL, and `llms.txt`.
- The registry in a separate repository ([ADR-0027](ADR-0027-registry-location-and-reviewers)).

The `fiscalyear` compatibility module and the pandas accessor move to 0.7, where the other ecosystem work is.

Proposed addition: **the comparison page** (quality track). Its model is jiff's COMPARE.md:

- one section per tool, with a pinned version;
- a note that the maintainer wrote the page;
- each claim backed by a script in `research/verification/`;
- a list of what the other tools do that fiscalclock does not.

**Gate G:** unchanged, plus:

- Every claim on the comparison page is reproduced by a script that the docs workflow runs.

## Phase 7: v0.7, interoperability and reach

This new phase takes calendars to where they are used. Exports and imports are **output and input formats of the CLI and a separate package**, not core operations, because design rule 1 forbids public functions named after an organisation or product. Whether a format name such as TMDL counts as a product name is a question for the ADR.

Scope:

1. **BI exports.** Each one is built from the dimension, so it adds no calendar logic:
   - a Power BI calendar: a TMDL table with its category mappings;
   - a dbt MetricFlow time spine with custom granularities;
   - a Looker custom-calendar table with `prev_week_num` and `prev_day_num`;
   - plain SQL `INSERT` statements and Parquet (FR-040).
2. **ERP imports.** Turn an exported period table into a `table` definition (ADR-0022), with special periods (ADR-0034), and report what could not be represented. Start with one ERP whose export format can be cited. The rest wait for a contributor with real data.
3. **Dataframe reach:**
   - the pandas accessor and the `fiscalyear` compatibility module (FR-086);
   - a Polars expression plugin, if the Arrow bulk path from 0.4 makes it thin.
4. **Runtime and packaging reach:**
   - Python wheels for musllinux, Linux aarch64 and Windows ARM64, and Pyodide;
   - JavaScript tested under Deno and Bun;
   - publishing to [JSR](https://jsr.io/docs/publishing-packages), once its support for WebAssembly packages is checked.
5. **The standalone conformance suite** (quality track).

**Gate H (proposed):**

1. Each BI export loads into its tool, and a week-to-date or period-over-period measure gives the values in a cited vector. The tool versions are recorded.
2. Each ERP import round-trips: importing a table and exporting its periods gives the same dates.
3. The conformance suite passes on every wheel and runtime that is published.
4. All earlier gate checks still pass.

## Phase 8: v0.8, where people already work

The theme is adoption: put fiscalclock inside the tools where people already build fiscal calendars by hand, and let others add calendars to the registry. Every integration calls the core or ships its output, so design rule 9 (identical results) holds everywhere.

Scope:

1. **A dbt package.**
   - It ships a fiscal date table that fiscalclock generates from a definition, and macros to join it.
   - It is listed on the dbt Hub.
   - It comes with a guide on building a 4-4-5 calendar with a 53rd week in dbt, which the research found missing.
   - It replaces the hand-written SQL in the answers people find today.
2. **A DuckDB community extension in Rust**, with SQL functions over the core's JSON API: locate a date, list periods, and a table function for the dimension. It ships only once DuckDB's Rust template supports community extensions.
3. **Warehouse and notebook recipes using the existing wheel**, each a tested guide:
   - Snowflake Python UDFs;
   - Databricks and Fabric notebooks;
   - Power BI's Python step.
4. **More ways to install:**
   - a conda-forge feedstock;
   - prebuilt CLI binaries from the 0.6 CLI;
   - listings in the MCP registry, and in awesome-rust and awesome-python once their rules are met.
5. **The registry opened to contributors**, on holidays' model:
   - an issue form for "add a company calendar";
   - a validation action that runs the entry's cited vectors;
   - one test file per entry;
   - a guide for contributors, including contributors who use AI agents.
6. **Importers from what people already have.** A converter from pandas `FY5253` and `FY5253Quarter` offset settings to a definition, and the ERP importers of 0.7 extended to a second ERP. Both run in the website's playground.
7. **Guides for the gaps the research found:**
   - choosing where the 53rd week goes;
   - a 4-4-5 calendar in pandas with labels;
   - parsing labels such as "FY26 Q3";
   - a date table for DuckDB, Postgres and Snowflake;
   - moving from a DAX pattern, dbt-date or fiscal-calendar, with narrow, cited differences;
   - government years in non-Gregorian calendars written as table years.
8. **One pull request upstream** to a host tool that would use fiscalclock as a dependency, such as an optional extra in a dataframe or forecasting library. Whether it is merged is not up to the project, so it is not a gate item.

**Gate I (proposed):**

1. The dbt package installs with `dbt deps` from its tag. On the DuckDB adapter in CI, its table equals `dimension` for the NRF, Apple and Vishay vectors.
2. The DuckDB extension passes the standalone conformance suite through SQL on every platform it is built for.
3. The add-a-calendar form and validation action have taken one entry from an issue to a merged registry entry.
4. Every guide's code runs in the website's example tests, and its output matches a cited vector.
5. All earlier gate checks still pass.

## Phase 9: v0.9, finance workflows and the last format changes

The theme is the questions finance teams ask after "which period is this?". It is also the last release in which the definition format and API may change before 1.0.

Scope:

1. **`check`: a dataset's periods against a calendar.**
   - Given rows that name periods by label or by dates, report each row that does not match a period of the definition, with the nearest candidates.
   - It is an operation of the JSON API and a CLI command for CSV files.
   - [DQC_0006](https://xbrl.us/dqc_0006) is the looser, industry-run version of this check.
2. **Alignment to calendar quarters and years.**
   - For a fiscal period, return the calendar quarter or year it aligns with, under a tolerance in days that the caller must give (no default, design rule 10).
   - This is how SEC frames group company facts.
   - Its name must not name the SEC (design rule 1).
   - Expected values come from the SEC's own frames data for cited companies, an independent source.
3. **Consolidation lag**, as an option of the 0.5 `map`:
   - for each entity period, the lag in days to the group period;
   - whether the lag is the same in every period;
   - a flag when the lag exceeds a limit the caller gives.

   The three-month limit of IFRS 10 and ASC 810 is not a default.
4. **`diff` between two definitions** over a date range: the dates whose period or label changes. The registry uses it to review changes to an entry.
5. **Seasons**, a named grouping of periods above quarters, only if a cited retailer calendar defines them. Otherwise it stays unscheduled.
6. **The 1.0 API review.**
   - Every public item in every package is listed with a decision: keep, rename or remove.
   - Every deprecated item is removed.
   - After 0.9.0, the format and API change only to fix a defect.

**Gate J (proposed):**

1. `check` vectors cover exact matches, near misses with candidates, and ambiguous labels. The CLI checks a sample file with a cited expected report.
2. Calendar-quarter alignment reproduces the SEC frame of every fact in the cited sample. The sample is drawn from the SEC's [companyfacts data](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) for companies with cited definitions, including a 52/53-week filer.
3. A consolidation vector reproduces a lag that a consolidated filing states. A cited filing has yet to be found, and the item is dropped if none is found.
4. `diff` properties pass: a definition diffed with itself is empty, and a definition with history diffed with its first rule changes exactly from the first change date.
5. The API review is published, and cargo-semver-checks and the bindings' type checks pass against it.
6. All earlier gate checks still pass.

## Phase 10: v1.0, stability

Scope, as on the Roadmap's Phase 7:

- Freeze spec version 1 and API version 1 (FR-089).
- Run ThreeTen-Extra's AccountingChronology as a second implementation in CI.
- Complete the documentation and cookbook.
- Do a security review of the parsers.

Proposed additions:

1. **Release candidates.** At least one `1.0.0-rc` published to all three registries, with a fixed period for feedback before 1.0.0.
2. **A support policy**:
   - which releases get fixes after 1.0;
   - how long 0.x definitions are accepted;
   - `upgrade()` (FR-088), if spec version 2 is ever planned.
3. **Documentation organised by [Diátaxis](https://diataxis.fr/)**: every page is a tutorial, a how-to guide, reference or explanation.
4. **The SLSA level and reproducible builds** stated with evidence (quality track).

There is no gate after this phase. 1.0.0 is published when every earlier gate check passes and an ADR agrees that the format can be frozen.

## How we will know it helps

None of these has a target, because no baseline exists yet. Each is recorded at every release, with its date and source:

- **Downloads:** per month, from the PyPI, npm and crates.io download APIs.
- **Reverse dependencies:** from [deps.dev](https://deps.dev/) and GitHub's dependents pages.
- **The registry:** its number of entries, and how many came from outside contributors.
- **Discussion:** Stack Overflow answers and forum threads that link to fiscalclock, counted through the Stack Exchange API.
- **Installs of the dbt package and the DuckDB extension**, where their registries publish counts. DuckDB publishes [download metrics](https://duckdb.org/community_extensions/download_metrics.html).

## What stays out

- **Holidays, business days, working hours, pay periods and sprints** ([ADR-0015](ADR-0015-scope-boundaries)). Users ask for them alongside fiscal calendars. fiscalclock answers with plain intervals that a holiday library can use.
- **Named calendars in any package** ([ADR-0004](ADR-0004-calendar-as-data-no-presets)). The registry and the docs hold examples.
- **Deferred shapes**: `extra_week.standalone` and `by_year`, `first_full` week numbering and `exceptions.overrides` (ADR-0035, ADR-0036, ADR-0038). They return only with a cited calendar that needs them.
- **Time zones** in the core (ADR-0006). The instant-to-date helper (FR-087) stays unscheduled.
- **Translated labels.** Templates already let users write labels in any language. Locale data would be a new dependency and is not planned.

## Decisions this needs

| ADR | Decides | Before |
| --- | --- | --- |
| [ADR-0039](ADR-0039-interoperability-release-and-quality-track) (Proposed) | Amend [ADR-0031](ADR-0031-themed-releases): reorder the releases for adoption as in [Adoption-first order](#adoption-first-order), with Phases 4 to 9 (0.4 to 1.0), Gates E to I and 1.x releases for the finance workflows; add the quality track to the gates | Any 0.4 work that depends on it |
| Next number | New dimension columns (sequence numbers, week of quarter and period, lengths) | 0.4 |
| Amend [ADR-0016](ADR-0016-required-modes-equivalent-day-and-proration) | Which 30/360 variants the proration basis names | 0.4 |
| Next number | Prior-period columns and the shift end-of-period rule | 0.5 |
| Next number | Exports and imports outside the core, and how design rule 1 applies to format names | 0.7 |
| Next number | The dbt package and DuckDB extension: where they live, who maintains them, how their versions follow the core's | 0.8 |
| Next number | `check`, calendar-quarter alignment, the consolidation lag and `diff`: their arguments, results and error codes | 0.9 |
| Next number | The 1.0 API review and the end of format changes after 0.9.0 | 0.9 |
| Next number | Support and deprecation policy after 1.0 | 1.0 |

## Sources

The research behind this page was read on 8 Dec 2026. Every link above was its source. Before any of it moves to [Analysis](Analysis) or [Evidence](Evidence), each figure needs an entry in `research/evidence/claims.json`, and the unverified items need their pages read.

Not checked in this round:

- Xero, Google Sheets and Databricks;
- UK and Australian retail calendars;
- the primary texts of ISDA 30/360 and ASC 606;
- the latest versions of the quality tools;
- whether GitHub's attestations meet a given SLSA level;
- pkg.go.dev and CRAN;
- Reddit, the dbt Slack and Discourse, and Power BI Community view counts (the pages refused automated reads);
- the definitions of the SEC's `dei` cover-page elements, and IFRS 10 paragraph B93;
- whether Excel and Google Sheets custom functions can load WebAssembly;
- whether the integrations that hold holidays as a dependency caused its growth (the evidence is correlation only).

<!-- cspell:ignore runtimes toolio fiscali Chargebee Kani endaligned TMDL Diátaxis Pyodide musllinux Scorecard ISDA SLSA Xero CRAN plugin merch pendulum dateutil workalendar hubcap Databricks Postgres companyfacts dei daxpatterns XBRL IFRS -->
