# ADR-0050: The usage guide for coding agents is the Agent Skill, also published as a docs page

The guide is one Markdown file, `skills/fiscalclock/SKILL.md`. The website publishes the same text at `https://fiscalclock.karthik.nz/guides/coding-agents/`.

Last reviewed: 23 Dec 2026

## Status

**Accepted (delegation)** on 23 Dec 2026: the maintainer delegated the 0.5 decisions.

## Context

The [Roadmap](Roadmap) puts a usage guide written for coding agents in 0.5 and leaves its form to an ADR. As of 23 Dec 2026 the repository already has:

- a short Agent Skill, [`skills/fiscalclock/SKILL.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/skills/fiscalclock/SKILL.md), whose code samples no test runs;
- `llms.txt`, `llms-full.txt` and a Markdown copy of every page on the documentation site ([`website/src/agents/`](https://github.com/Karthik-beta/fiscalclock/tree/main/website/src/agents));
- [`context7.json`](https://github.com/Karthik-beta/fiscalclock/blob/main/context7.json), with rules for agents that use Context7;
- a README in each package.

None of these says how to obtain a definition, to confirm it with the user, or what to do about each error code.

## Decision drivers

- Reach agents working in a user's project, which does not contain this repository.
- One source of the text.
- Every code sample is covered by a test.
- No new packaging or publishing step.

## Considered options

### Option 1: A docs page only

Pros: indexed through `llms.txt`; its examples use the site's tested files. Cons: an agent reads it only if it looks for it.

### Option 2: The existing Agent Skill, also published as a docs page (chosen)

Pros: a user installs the skill into their project with one command; agents without skills reach the same text through the site and Context7. Cons: a Markdown file cannot import the example files, so a test must hold its code blocks equal to them; an installed copy of the skill does not update by itself.

### Option 3: A file inside the npm and PyPI packages, such as `AGENTS.md`

Pros: matches the installed version. Cons: agents do not look inside dependencies by default; two more copies to ship; nothing reaches users until a release.

## Decision

Option 2.

- The website imports the file as it imports the spec.
- A website unit test requires every code block in it to equal a file in `docs/examples/` or a tested website example, and its error table to name each code of the catalogue once.
- It describes only released features. MCP, `describe` and `infer` are added when the release that has them is out.

## Consequences

Good: one text, no new artefact to publish, samples that cannot drift from the tested ones.

Bad: a new error code or a changed example needs an edit to this file too. Samples are in Python, with one in JavaScript and none in Rust.

## Links

- [Roadmap](Roadmap), [Agents-and-MCP](Agents-and-MCP), [ADR-0013](ADR-0013-mcp-server-in-npm-and-pypi-packages), [ADR-0046](ADR-0046-scope-of-0-5)
