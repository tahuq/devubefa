# zekew

zekew exists because inreplyto inventory on email addresses and headers kept going wrong in our scripts.

zekew - inreplyto inventory for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while display names with commas must be quoted.

## Running it

```sh
python -m zekew sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
zekew [repair] address #1: plus addressing (user+tag) is supported by many providers bu
zekew [note] address #2: display names with commas must be quoted
zekew [note] address #3: a valid syntax says nothing about whether the mailbox exists
zekew [note] address #4: header lines must be folded under 998 characters
zekew [repair] address #5: internationalized addresses need SMTPUTF8 support end to end
zekew [note] address #6: the local part is case-sensitive by spec but almost never in
zekew [repair] address #7: plus addressing (user+tag) is supported by many providers bu
zekew [repair] address #8: display names with commas must be quoted
zekew [pass] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zekew only handles inreplyto inventory for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
