# qimuq

qimuq is a Python utility that inspects URLs for schemeless tally issues and returns a precise exit code.

qimuq - schemeless tally for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Running it

```sh
python -m qimuq sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
qimuq [pass] URL #1: query parameter order is not significant to most servers but
qimuq [repair] URL #2: internationalized domain names are compared in punycode form
qimuq [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
qimuq [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
qimuq [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
qimuq [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qimuq only handles schemeless tally for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
