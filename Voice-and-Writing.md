<!-- cspell:words Fiscalclock FiscalClock -->

# Voice and writing

This page sets out how fiscalclock writes in its docs, README, release notes and error messages, with do and don't examples taken from the project.

Last reviewed: 15 Nov 2026

## What this is and why it matters

Voice is how a project sounds in writing; tone is how that voice adjusts to the place, such as a tutorial or an error message. fiscalclock's readers use its results for financial reporting dates, so every sentence has to be checkable and nothing may sound larger than its evidence. These rules apply the repository's [evidence rules](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#evidence-rules) and the [personality](Brand-Foundation#personality) to writing. Use the words defined on the project [Glossary](Glossary), including its "Do not write" column.

In the examples below, a "Do" in quotation marks is real fiscalclock text and links its source. Every "Don't" is written for this page to show the contrast; none of it appears in the project.

## Rules for every text

| Rule | Do | Don't | Basis |
| --- | --- | --- | --- |
| British English | colour, organisation, licence, recognised | color, organization, license (as a noun), recognized | [`cspell.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/cspell.json) sets `en-GB` and disables the US dictionaries. |
| The product name is always lowercase `fiscalclock`, even at the start of a sentence | "fiscalclock is an open-source fiscal calendar engine." | "Fiscalclock is…", "FiscalClock", "Fiscal Clock" | The package name on crates.io, PyPI and npm, and every sentence of the [README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md) and [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md). |
| Sentence-case headings: capital only on the first word and on names | "Why you can check the results" | "Why You Can Check The Results" | Every heading in the README and on this wiki. |
| No superlatives or marketing words | "fiscalclock aims to be one open, data-defined engine whose answers are identical in Rust, Python and JavaScript." ([README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md#why-it-exists)) | "The best-in-class, blazing-fast fiscal calendar library." | [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#evidence-rules) evidence rule 5 |
| Narrow, defensible comparisons | "the crates.io search for "fiscal" found no 52/53-week or 4-4-5 calendar engine as of 31 Oct 2026" ([PDR](PDR#problem)) | "The only fiscal calendar engine." | Evidence rule 5 |
| Cite a source or a reproducible check for every fact | "112 vector files with 4,070 cases in `conformance/`" with a link ([README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md#why-you-can-check-the-results)) | "Thousands of tests." | Evidence rule 1 |
| Write `as of <date>` for anything that can change | "Status as of 31 Oct 2026" ([Home](Home)) | "The latest version is 0.1.0." | Evidence rule 2 |
| Mark illustrative or unverified material where it appears | "It is an example, not a built-in: fiscalclock has no named calendars." ([README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md#what-a-definition-looks-like)) | An example definition with no label | Evidence rule 4 |
| Plain verbs | "fiscalclock tells you which fiscal year, quarter, period and week any date falls in" ([README](https://github.com/Karthik-beta/fiscalclock/)) | "fiscalclock empowers teams to leverage fiscal insights" | Evidence rule 5; [personality](Brand-Foundation#personality) |
| Say what is built and what is planned | "A command-line interface is planned for 0.4.0 and an MCP server for 0.5.0" ([README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md#packages)) | "Comes with a CLI and MCP server." | [Glossary](Glossary#project-process): "built" and "planned" |

## Dates and numbers

| Rule | Do | Don't | Basis |
| --- | --- | --- | --- |
| Dates that are data (results, bounds, examples, table cells) are ISO `YYYY-MM-DD` | `2023-01-29` (start, included) to `2024-02-04` (end_exclusive, excluded) | 1/29/23, 29/01/2023, Jan 29th | [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#conventions); [trust research](https://github.com/Karthik-beta/fiscalclock/blob/main/design/research/trust-and-credibility.md#the-rules-in-one-table) R8 |
| Give both bounds of a period, or the last day as well | "`end_exclusive` 2024-02-04, `last_day` 2024-02-03" | "ends 2024-02-04" (which reads as inclusive) | [ADR-0007](ADR-0007-half-open-intervals) |
| Review and "as of" stamps in prose use day, short month and year | "Last reviewed: 1 Nov 2026" | "Last reviewed: 11/01/2026" | Current practice on every wiki page; see the open question below. |
| Thousands separators in prose counts | "4,070 cases" | "4070 cases" | [README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md#why-you-can-check-the-results) |

## Tone by place

| Place | Tone | Do | Don't |
| --- | --- | --- | --- |
| Docs | Second person, task first, then the explanation | "You describe your organisation's fiscal calendar as a JSON definition, and fiscalclock tells you…" ([Home](Home)) | "In this amazing guide we'll explore the exciting world of fiscal calendars!" |
| README | Fixed order that is easy to scan: what it is, status, packages, one example, why you can check the results, licence | "**Status:** 0.1.0 is the first release. The definition format and API are version 1 drafts and may change before 1.0" ([README](https://github.com/Karthik-beta/fiscalclock/blob/main/README.md)) | A hero slogan, a logo wall or badges that nothing computes ([trust research](https://github.com/Karthik-beta/fiscalclock/blob/main/design/research/trust-and-credibility.md#71-badges-assessment-signals-versus-decoration)) |
| Release notes | [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) sections (Added, Changed, Fixed and so on), one fact per line, ISO date in the heading | "## [0.1.0] - 2026-10-31" then "Python package `fiscalclock` (CPython 3.10 and later, and free-threaded CPython 3.14)…" ([CHANGELOG](https://github.com/Karthik-beta/fiscalclock/blob/main/CHANGELOG.md)) | "Huge release, lots of goodies inside!" with exclamation marks and emoji |
| Error messages | As the core writes them today: lowercase, no final full stop; the `message` says what is wrong and what was expected, the `hint` says what to do | See the next section | "Error!", "Invalid input.", "Something went wrong" |

## Error messages

Every error is an object with a stable `code` from the [error catalogue](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error-catalogue), a JSON `path` to the offending field, a `message`, a `hint` where one helps, and `details` (`null` or an object) ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#design-rules) design rule 7; [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error)). The `code` and `path` are the contract; tests must not depend on the wording of `message` or `hint`.

The example from the spec:

```json
{"code":"WEEKS_SUM_MISMATCH","path":"subdivision.periods","message":"periods sum to 51 weeks, expected 52","hint":"add one week to a period","details":null}
```

| Part | Do (real text from the core) | Don't | Why |
| --- | --- | --- | --- |
| `code` | `AMBIGUOUS_LABEL` | `PARSE_ERROR`, `ERR_42` | Codes name the condition, in upper snake case, and are listed in the catalogue in the same pull request that adds them. |
| `path` | `subdivision.extra_week`, `label` | "in your config" | A JSON path lets a person or a program go straight to the field. |
| `message` | `"FY2026" matches 2 periods` (`AMBIGUOUS_LABEL`, from [`calendar.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/src/calendar.rs)) | "Ambiguous input." | State the fact with the values involved. The label and count in this example are illustrative; the wording pattern is the core's. |
| `message` with a reason | "extra_week is missing, but every week-based rule produces 53-week years (71 in every 400 years)" (`EXTRA_WEEK_MISSING`, from [`definition.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/src/definition.rs)) | "extra_week is required." | Say why the field is needed when the reason is not obvious. |
| `hint` | "pick one of the candidates, or make the templates distinct" (`AMBIGUOUS_LABEL`) | "Please try again." | An imperative the reader can act on. |
| `hint` for a type mistake | "convert the timestamp to a date in the time zone you mean, then pass that date" (`TIMESTAMP_REJECTED`, from [`json.rs`](https://github.com/Karthik-beta/fiscalclock/blob/main/crates/core/src/json.rs)) | "Dates only!" | Name the fix and the decision only the caller can make (which time zone). |
| `details` | `AMBIGUOUS_LABEL` lists every candidate, never picks one | Silently returning the first match | [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error); [AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#design-rules) design rule 8 |

## Writing about AI agents

fiscalclock is meant to be usable by software agents ([PDR](PDR#goals) goal 5), and AI agents are one of its audiences ([DD-002](Design-Decisions)). Write about them the way you write about any other caller: say what they can call and what they get back.

| Do | Don't | Why |
| --- | --- | --- |
| "Every error has a stable `code`, a JSON `path`, a `message`, a `hint` where one helps, and `details`." ([Agents-and-MCP](Agents-and-MCP)) | "AI-native error handling" | Names the actual feature. |
| "`explain` returns the step-by-step rule trace for a date." ([Glossary](Glossary)) | "Agents understand your calendar." | Says what the operation returns, not what a model might do with it. |
| "The MCP server is planned for 0.5." ([ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages)) | "Ready for agents" while the MCP server is not built | Built and planned are kept apart. |
| "software agents", "AI agents", "agents" | "agentic", "for the AI era", "AI-powered" | Slogans of this kind were found on peer sites and are on the list of clichés to avoid ([peer analysis](https://github.com/Karthik-beta/fiscalclock/blob/main/design/research/peer-analysis.md#tone), [research brief](https://github.com/Karthik-beta/fiscalclock/blob/main/design/research-brief.md#1-what-respected-docs-sites-have-in-common)). |

fiscalclock computes its answers with fixed rules and reads no clock ([ADR-0017](ADR-0017-pure-deterministic-core)); never imply that it uses a model or guesses.

## Words to avoid

| Avoid | Write instead |
| --- | --- |
| blazing, revolutionary, best-in-class, the only ([AGENTS.md](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#evidence-rules)), seamless | A specific, sourced fact, or nothing |
| config, preset, calendar hash | definition, example definition, `calendar_id` ([Glossary](Glossary)) |
| leverage, utilise, empower | use, help, let |

## Open questions

- None at present. Date style was settled by [DD-028](Design-Decisions): ISO `YYYY-MM-DD` in code, tables, results and diagrams; "1 Nov 2026" in running prose, including "as of" and "Last reviewed" stamps.

## Links

- [AGENTS.md evidence rules](https://github.com/Karthik-beta/fiscalclock/blob/main/AGENTS.md#evidence-rules)
- [Error catalogue in `spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#error-catalogue)
- [Glossary](Glossary) for fiscal terms and words to avoid
- [Brand-Foundation](Brand-Foundation) for the personality behind these rules
- [Design-System](Design-System), the hub for all design pages
