# xetor

xetor checks dates and durations for timer breakdown problems and prints a short, stable report you can diff in CI.

xetor - timer breakdown for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xetor sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
xetor [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
xetor [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
xetor [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
xetor [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
xetor [pass] timestamp #5: the IANA time zone database changes several times a year
xetor [repair] timestamp #6: adding a month to January 31 has no single right answer
xetor [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
xetor [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
xetor [repair] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
