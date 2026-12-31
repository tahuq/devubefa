# fasuh

I wrote fasuh after the third time mole quota in measured quantities broke a release; it is one TypeScript file.

fasuh - mole quota for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fasuh sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, dimensionless ratios still need a stated base to compare.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
fasuh [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
fasuh [note] quantity #2: dimensionless ratios still need a stated base to compare
fasuh [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
fasuh [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
fasuh [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
fasuh [note] quantity #6: US customary and imperial gallons differ by about 20 percent
fasuh [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fasuh only handles mole quota for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
