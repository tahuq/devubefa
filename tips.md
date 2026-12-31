# zesan

zesan exists because honeypot glance on email addresses and headers kept going wrong in our scripts.

zesan - honeypot glance for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m zesan sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
zesan [note] address #1: a valid syntax says nothing about whether the mailbox exists
zesan [pass] address #2: plus addressing (user+tag) is supported by many providers bu
zesan [pass] address #3: header lines must be folded under 998 characters
zesan [note] address #4: internationalized addresses need SMTPUTF8 support end to end
zesan [note] address #5: the local part is case-sensitive by spec but almost never in
zesan [pass] address #6: display names with commas must be quoted
zesan [repair] address #7: a valid syntax says nothing about whether the mailbox exists
zesan [repair] address #8: plus addressing (user+tag) is supported by many providers bu
zesan [repair] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zesan only handles honeypot glance for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
