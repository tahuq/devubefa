# parid

parid exists because minttl metrics on DNS records kept going wrong in our scripts.

parid - minttl metrics for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Running it

```sh
npx parid sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
parid [note] record #1: wildcard records do not match names that exist with other ty
parid [repair] record #2: trailing dots make a name absolute; without one it may be co
parid [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
parid [repair] record #4: TXT records longer than 255 bytes are split into several str
parid [note] record #5: a CNAME cannot coexist with other records at the same name
parid [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
parid [pass] record #7: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
