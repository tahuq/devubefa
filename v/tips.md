# jaheh

I wrote jaheh after the third time solar outline in dates and durations broke a release; it is one TypeScript file.

jaheh - solar outline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jaheh sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
jaheh [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
jaheh [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
jaheh [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
jaheh [repair] timestamp #4: adding a month to January 31 has no single right answer
jaheh [pass] timestamp #5: the IANA time zone database changes several times a year
jaheh [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
jaheh [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
jaheh [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
jaheh [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
