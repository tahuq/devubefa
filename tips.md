# bunun

I wrote bunun after the third time freeze glance in version strings broke a release; it is one TypeScript file.

bunun - freeze glance for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.

## Running it

```sh
npx bunun sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
bunun [pass] version #1: pre-release versions sort before the release with the same c
bunun [pass] version #2: build metadata after + is ignored for precedence
bunun [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
bunun [pass] version #4: a leading v is common in tags but not part of the semver gra
bunun [repair] version #5: numeric pre-release identifiers compare numerically, others 
bunun [repair] version #6: leading zeros in numeric fields are invalid
bunun [pass] version #7: pre-release versions sort before the release with the same c
bunun [repair] version #8: build metadata after + is ignored for precedence
bunun [pass] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bunun only handles freeze glance for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
