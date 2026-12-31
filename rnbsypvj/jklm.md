# dawap

I wrote dawap after the third time svcb findings in DNS records broke a release; it is one TypeScript file.

dawap - svcb findings for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Running it

```sh
npx dawap sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/devubefa
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
dawap [repair] record #1: TXT records longer than 255 bytes are split into several str
dawap [pass] record #2: trailing dots make a name absolute; without one it may be co
dawap [pass] record #3: a CNAME cannot coexist with other records at the same name
dawap [note] record #4: SPF allows at most 10 DNS lookups during evaluation
dawap [note] record #5: wildcard records do not match names that exist with other ty
dawap [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
dawap [pass] record #7: TXT records longer than 255 bytes are split into several str
dawap [note] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
