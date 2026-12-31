# lumoj

lumoj is a TypeScript utility that inspects measured quantities for tablespoon listing issues and returns a precise exit code.

lumoj - tablespoon listing for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx lumoj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
lumoj [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
lumoj [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
lumoj [note] quantity #3: dimensionless ratios still need a stated base to compare
lumoj [note] quantity #4: the abbreviation m can mean metre or minute depending on con
lumoj [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
lumoj [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
lumoj [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
lumoj [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lumoj only handles tablespoon listing for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
