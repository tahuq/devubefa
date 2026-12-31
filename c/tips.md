# rakih

rakih checks measured quantities for baud coverage problems and prints a short, stable report you can diff in CI.

rakih - baud coverage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rakih sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
rakih [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
rakih [note] quantity #2: US customary and imperial gallons differ by about 20 percent
rakih [repair] quantity #3: dimensionless ratios still need a stated base to compare
rakih [note] quantity #4: floating-point rounding makes repeated unit conversion drift
rakih [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
rakih [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
rakih [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
rakih [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
rakih [repair] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
