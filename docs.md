# xezor

xezor checks TOML files for cargo sample problems and prints a short, stable report you can diff in CI.

xezor - cargo sample for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m xezor sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
xezor [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
xezor [repair] table #2: integers are 64-bit, so larger values must be strings
xezor [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
xezor [note] table #4: a table cannot be defined twice, even with the same keys
xezor [repair] table #5: dotted keys and table headers can define the same table in c
xezor [note] table #6: local date-times carry no offset and are easy to misread as 
xezor [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
xezor [pass] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xezor only handles cargo sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
