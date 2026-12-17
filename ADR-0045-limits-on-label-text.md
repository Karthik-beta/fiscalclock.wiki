# ADR-0045: Limits on label text

A label template, an era `name` and `eras.year_one` have at most 256 characters, `naming.schemes` has at most 32 schemes, and one `dimension` call writes at most 128 MiB of label text.

Last reviewed: 17 Dec 2026

## Status

**Accepted** on 17 Dec 2026 by the maintainer. It was decided in private because it fixes an unpublished vulnerability, GHSA-rqww-72rq-4gqh, and is published with the fix, so it had no Design decisions discussion.

## Context

- [ASSURANCE.md](https://github.com/Karthik-beta/fiscalclock/blob/main/ASSURANCE.md) requires that no input makes a call allocate without bound, because an application may pass a user's definition straight through.
- The number of days in a `dimension` call was limited (146,097), but the size of a row was not. Every row repeats every label, templates had no maximum length, and a definition could have any number of schemes.
- A template can repeat `{era}`, so one label could be as long as the template's length times the era name's. Measured with the 0.4.0-rc.2 command-line binary: a 42,732-byte definition gave 18,006,750 bytes for one day.
- Validation errors inside a scheme repeat the scheme's name in their paths, even when the name is itself invalid for its length. Measured the same way: a 25,948-byte definition gave 8,408,005 bytes of errors.

## Decision drivers

- The bound holds for every definition and every range, and is stated in the spec.
- Real calendars are not affected. The longest template in `conformance/vectors/cited/` and `docs/examples/` is far below 256 characters.
- The same input gives the same result in every language, so the limit counts text, not memory.

## Considered options

**Option A: limit only the output of `dimension`.**

- Pro: no definition stops validating.
- Con: `format` returns one label, and era repetition alone makes that label grow with the square of the definition's size.

**Option B: limit only the definition.**

- Pro: one place to check.
- Con: 32 schemes of four 256-character templates over 146,097 days still ask for gigabytes, so the limits would have to be far lower to bound `dimension`.

**Option C (chosen): both.** Short texts bound one label; a limit on the total bounds one call.

- Con: definitions over the limits, which 0.3.0 accepted, no longer validate, and some long ranges must be split.

**Option D: leave it to the application.**

- Pro: no change.
- Con: it gives up the requirement in ASSURANCE.md, and an application cannot easily predict the size of the output.

## Decision

Option C.

- A template, an era `name` or `eras.year_one` of more than 256 characters (Unicode code points) is `INVALID_VALUE` at its path. The JSON Schema states the same limits.
- More than 32 schemes is `INVALID_VALUE` at `naming.schemes`.
- A scheme whose name is longer than the 32 bytes allowed is not read further: only the name's error is reported.
- `dimension` and `dimension_csv` return `INVALID_ARGUMENT` at `end_exclusive` when the UTF-8 bytes of the label columns' names and labels, added up over every day, exceed 134,217,728 (128 MiB). The check comes after `OUT_OF_RANGE`.

## Consequences

- A definition with one scheme and four labels of about 12 characters uses about 16 MB of the 128 MiB over the full 400 years, so ordinary calendars can still export the whole range in one call.
- Raising a limit later is compatible; lowering one is not.
- The limits are part of the definition format and the API, so changing them needs an ADR.
- Evidence: six conformance vectors in `conformance/vectors/errors/`, whose expected results come from the spec and from the independent oracle, and tests at and just over each limit in `crates/core/tests/edges.rs`.

## Links

- [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md#naming), [`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md#dimension)
- [ADR-0037](ADR-0037-eras-and-templates-ambiguous) (eras), [ADR-0042](ADR-0042-dimension-columns-for-0-4) (dimension columns)
