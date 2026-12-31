# zogen

zogen is a TypeScript utility that inspects dates and durations for gregorian outline issues and returns a precise exit code.

zogen - gregorian outline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zogen sample.time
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
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
zogen [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
zogen [pass] timestamp #2: adding a month to January 31 has no single right answer
zogen [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
zogen [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
zogen [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
zogen [repair] timestamp #6: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zogen only handles gregorian outline for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
