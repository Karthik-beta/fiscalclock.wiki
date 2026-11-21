# ADR-0037: Eras, and no `TEMPLATES_AMBIGUOUS` in spec version 1

A naming scheme can carry an era table, which the placeholders `{era}` and `{era_year}` use to write labels such as 令和8年度. `TEMPLATES_AMBIGUOUS` is not added to spec version 1: rejecting ambiguous templates at validation would reject definitions that 0.2.0 accepts, and `parse` already reports an ambiguous label with `AMBIGUOUS_LABEL`.

Last reviewed: 21 Nov 2026

## Status

**Accepted** on 21 Nov 2026 by the maintainer, proposed in [issue #83](https://github.com/Karthik-beta/fiscalclock/issues/83). Eras are planned for 0.3 ([ADR-0031](ADR-0031-themed-releases)); the implementation is [issue #90](https://github.com/Karthik-beta/fiscalclock/issues/90). The discussion is on issue #83, because the Design decisions category of Discussions does not exist yet.

## Context

### Eras

FR-034 on the [PDR](PDR) asks for era tables. Japanese public bodies name their fiscal years by era. The [Evidence](Evidence) page records, as of 21 Nov 2026:

- Japan's fiscal year runs from 1 April to 31 March: "国の会計年度は、毎年四月一日に始まり、翌年三月三十一日に終るものとする。" ([財政法](https://laws.e-gov.go.jp/law/322AC0000000034)); the Local Autonomy Act says the same for local governments.
- 令和8年度 runs from 1 April 2026 to 31 March 2027: the Yamagata Labour Bureau gives the period of its 令和8年度 rates as "令和8年4月1日～令和9年3月31日" ([MHLW](https://jsite.mhlw.go.jp/yamagata-roudoukyoku/koyouhoken-20260316.html)), and Sakura City publishes 令和8年度 budget documents ([Sakura City](https://www.city.sakura.lg.jp/soshiki/zaiseika/73/3214.html)).
- The fiscal year from April 2019 began under Heisei. From the era change on 1 May 2019, Nagoya renamed it from 平成31年度 to 令和元年度, while documents printed before then keep 平成 ([City of Nagoya](https://www.city.nagoya.jp/shisei/zaisei/1002655/1034927/1002876/1002877/1002878/1002885/1002888.html)). One fiscal year has two labels in real use.
- Year 1 of an era is written 元 in those labels (令和元年度), but the MLIT conversion table writes "令和1年" ([MLIT](https://jutaku-shoene2026.mlit.go.jp/wareki-seireki/)). Both forms are in official use.

So an era label needs, per era, its name, the calendar year that is its year 1, and the first fiscal year it labels, which is an organisation's choice when an era starts mid-year. How year 1 is written is also a choice.

### `TEMPLATES_AMBIGUOUS`

FR-014 also asks for `TEMPLATES_AMBIGUOUS`: reject at validation a scheme whose templates can give two periods the same label. Today such a label is reported when it is parsed: `parse` returns `AMBIGUOUS_LABEL` with every candidate ([`spec/api-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/api-v1.md)).

Definitions that 0.2.0 accepts can produce one label for two periods. Two schemes that both write the year as `{yyyy}` with different `offset` values give the same string to two different fiscal years. A validation error for them would make a valid 0.2.0 definition invalid, which the 0.3 compatibility promise rules out: every definition 0.2.0 accepts keeps its meaning.

## Decision drivers

- Reproduce cited era labels exactly, including both labels of the 2019 fiscal year.
- No silent defaults (design rule 10): the first fiscal year of an era and the way year 1 is written are the user's choices.
- Every definition 0.2.0 accepts stays valid.

## Considered options

### Where the era table goes

#### Option A: In each scheme, in that scheme's year numbers (chosen)

Pros:

- The spec already reserves `eras` in the scheme. Era years count from the scheme's year number, which for 年度 labels is the calendar year of the fiscal year's first day (`year_number: "start"`).
- Two schemes can carry two era tables, so 平成31年度 and 令和元年度 can both name the 2019 fiscal year.

Cons:

- A definition with several era schemes repeats the table.

#### Option B: One table in `naming`, keyed by dates

Pros:

- Written once.

Cons:

- It cannot give one fiscal year two era labels, which Nagoya's renaming needs.

### Year 1

#### Option 1: Always the digit 1

Cons: cannot produce 令和元年度.

#### Option 2: A required `year_one` string in the era table (chosen)

Pros: both 令和元年度 and 令和1年 can be written, and neither is a default.

### `TEMPLATES_AMBIGUOUS`

#### Option X: Reject every scheme set that can give two periods one label

Cons: rejects definitions that 0.2.0 accepts, such as the two-scheme example above.

#### Option Y: Reject only templates that use features new in 0.3

Cons: one rule for old placeholders and another for new ones, which a user cannot predict from the template.

#### Option Z: Not in spec version 1; ambiguity stays a `parse` error (chosen)

Pros: no accepted definition changes; design rule 8 is already met at parse time.

Cons: an ambiguous template is found when a label is parsed, not when the definition is validated.

## Decision

Options A, 2 and Z.

### Shape

`naming.schemes.<name>.eras` is an object:

```json
"eras": {
  "year_one": "元",
  "list": [
    { "name": "平成", "year_one": 1989, "first_year": 1989 },
    { "name": "令和", "year_one": 2019, "first_year": 2019 }
  ]
}
```

- `eras.year_one` (string, required, not empty): the text written for era year 1.
- `list` (array, required, at least one entry). Each entry has `name` (string, not empty, unique in the list), `year_one` (the scheme's year number whose era year is 1) and `first_year` (the first year number this scheme labels with the era). `first_year` is at least `year_one`, and strictly increases along the list (`INVALID_VALUE` otherwise).

An era labels the year numbers from its `first_year` up to the year before the next entry's `first_year`; the last era has no end. With the list above and `year_number: "start"`, the 2019 fiscal year is 令和元年度. A second scheme whose 令和 entry has `"first_year": 2020` labels it 平成31年度.

### Placeholders

- `{era}`: the name of the era that labels the fiscal year.
- `{era_year}`: the year number minus the era's `year_one`, plus 1, unpadded; `eras.year_one` when that is 1.

Both are allowed at every level, and only together (`INVALID_TEMPLATE` otherwise). Together they count as the template's year placeholder. Either one in a scheme without `eras` is `INVALID_TEMPLATE`.

`format` for a fiscal year before the first era's `first_year` is a new error, `ERA_NOT_DEFINED`, at `period`. `parse` reads the era name and the era year (`eras.year_one` or digits), computes the year number, and matches only if that era labels it; otherwise the template does not match.

`year_number: "table"` is unchanged: [ADR-0022](ADR-0022-table-years-with-period-boundaries) makes it `INVALID_VALUE` in 0.3.

### `TEMPLATES_AMBIGUOUS`

Not added to spec version 1. An ambiguous label stays `AMBIGUOUS_LABEL` from `parse`, with every candidate. A later spec version may add a validation check, under its own ADR.

## Consequences

Good:

- Cited Japanese labels, including both names of the 2019 fiscal year, can be produced and parsed.
- No accepted definition changes.

Bad:

- A user who wants both 平成31年度 and 令和元年度 writes two schemes.
- FR-014's `TEMPLATES_AMBIGUOUS` is not met; ambiguity is caught only when a label is parsed.
- Era names in kanji make `parse` depend on exact Unicode text; full-width digits are not read.

What 0.3 must implement (issue #90): the shape, placeholders and `parse` rule above in [`spec/definition-v1.md`](https://github.com/Karthik-beta/fiscalclock/blob/main/spec/definition-v1.md), `ERA_NOT_DEFINED` in the catalogue, and a cited vector for 令和8年度 and 令和元年度.

## Links

- [PDR](PDR) FR-014 and FR-034; [Analysis](Analysis); [Evidence](Evidence)
- Related: [ADR-0010](ADR-0010-structured-errors-ambiguity-is-an-error), [ADR-0022](ADR-0022-table-years-with-period-boundaries), [ADR-0029](ADR-0029-unique-year-numbers-and-majority-naming)
