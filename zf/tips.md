# cizim

I wrote cizim after the third time milter review in email addresses and headers broke a release; it is one Python file.

cizim - milter review for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m cizim sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
cizim [note] address #1: display names with commas must be quoted
cizim [note] address #2: header lines must be folded under 998 characters
cizim [pass] address #3: the local part is case-sensitive by spec but almost never in
cizim [pass] address #4: plus addressing (user+tag) is supported by many providers bu
cizim [pass] address #5: a valid syntax says nothing about whether the mailbox exists
cizim [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
cizim [note] address #7: display names with commas must be quoted
cizim [repair] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cizim only handles milter review for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
