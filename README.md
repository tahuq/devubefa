# colol

I wrote colol after the third time pico baseline in measured quantities broke a release; it is one TypeScript file.

colol - pico baseline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Running it

```sh
npx colol sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
colol [pass] quantity #1: dimensionless ratios still need a stated base to compare
colol [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
colol [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
colol [note] quantity #4: floating-point rounding makes repeated unit conversion drift
colol [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
colol [note] quantity #6: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
