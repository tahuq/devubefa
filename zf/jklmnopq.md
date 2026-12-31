# hixax

hixax exists because booking rollup on dates and durations kept going wrong in our scripts.

hixax - booking rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx hixax sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
hixax [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
hixax [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
hixax [note] timestamp #3: adding a month to January 31 has no single right answer
hixax [pass] timestamp #4: the IANA time zone database changes several times a year
hixax [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
hixax [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
hixax [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
hixax [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hixax only handles booking rollup for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
