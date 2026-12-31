# mapeg

mapeg checks TOML files for delimiter hotspot problems and prints a short, stable report you can diff in CI.

mapeg - delimiter hotspot for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mapeg sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, integers are 64-bit, so larger values must be strings.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
mapeg [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
mapeg [repair] table #2: integers are 64-bit, so larger values must be strings
mapeg [repair] table #3: a table cannot be defined twice, even with the same keys
mapeg [repair] table #4: local date-times carry no offset and are easy to misread as 
mapeg [note] table #5: dotted keys and table headers can define the same table in c
mapeg [note] table #6: inline tables cannot span multiple lines in TOML 1.0
mapeg [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
mapeg [repair] table #8: integers are 64-bit, so larger values must be strings
mapeg [pass] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
