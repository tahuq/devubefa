# rocip

rocip checks version strings for monotonic checkup problems and prints a short, stable report you can diff in CI.

rocip - monotonic checkup for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rocip sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
rocip [pass] version #1: numeric pre-release identifiers compare numerically, others 
rocip [repair] version #2: a leading v is common in tags but not part of the semver gra
rocip [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
rocip [note] version #4: build metadata after + is ignored for precedence
rocip [repair] version #5: leading zeros in numeric fields are invalid
rocip [repair] version #6: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rocip only handles monotonic checkup for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
