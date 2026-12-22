# ceqap

Want to check sequence usage in SQL without adopting a large toolkit? This small Python program, ceqap, handles exactly that task.

ceqap - tiny Python helper that audits sequences in SQL


## Where to read more

- [Operating guide](./USAGE.md) - how to invoke it, switches and return values
- [Rationale](./DESIGN.md) - what it covers and why reports look as they do
- [Asked often](./FAQ.md) - sequence audit answers
- [Version notes](./CHANGELOG.md) - differences between releases
- [Worked samples](./EXAMPLES.md) - inputs paired with results
- [Downloads](../../releases), and a [community wiki](../../wiki)

## Reason to exist

Teams usually run into this only in corner situations, so mistakes creep in: text inside remarks may mislead a simple statement splitter, while the final `;` is mandatory for certain clients and dispensable for others.

## Getting set up

```sh
python -m pip install -U git+ssh://git@github.com/fehoz/ceqap
```

It has zero dependencies when running. Tested with Python 3.10+.

## How to run

```sh
python -m ceqap queries.sql
```

It can also be called programmatically:

```python
import main

rc = main.run(["--fix", "schema.sql"])
print(rc)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 4 on bad input.

## Options

| Switch | Behaviour |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | save a repaired duplicate beside the source |
| `--report json` | emit each finding as its own JSON line |

## Tricky cases covered

- A semicolon can sit inside quoted text.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- Testing for NULL requires IS NULL rather than an equals sign.

## Common questions

**Does output vary between runs?**
No, it holds steady. Results come sorted, hence repeating a run on one file gives matching text.

**How does it handle big files?**
Where possible, SQL is consumed incrementally, keeping RAM roughly constant.


## Trade-offs

It favours predictable behaviour over speed on pathological inputs.

## Getting involved

A report that includes a tiny example which fails helps the most.

## Background

Remarks are able to conceal pieces of a query from a simplistic splitter. A trailing semicolon is optional in some clients and required in others. Quoted strings may hold the ; character. Name quoting varies by engine: brackets, backticks or double quotes. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =.

## What results look like

```
ceqap: statement 1: ok - comments can hide parts of a statement from naive splitters
ceqap: statement 2: fix - a trailing semicolon is optional in some clients and require
ceqap: statement 3: ok - string literals may contain semicolons
ceqap: statement 4: ok - identifier quoting differs between dialects (double quotes, 
```

## Testing

All the tricky cases go through main.py, with output matched exactly against saved files. Every repaired defect gets its own sample and expected result.

## Design choices

Where meaning is unclear, that is reported and nothing is assumed. Behaviour is set by switches alone, with no settings file. Results are printed to standard output, failures to the error stream.

## Changelog

- 0.1.0: first release.
