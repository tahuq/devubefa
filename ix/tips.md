# pogew

pogew exists because ciphers breakdown on TLS certificates kept going wrong in our scripts.

pogew - ciphers breakdown for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m pogew sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
pogew [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
pogew [repair] certificate #2: intermediate certificates must be sent by the server; client
pogew [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
pogew [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
pogew [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
pogew [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pogew only handles ciphers breakdown for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

pogew only handles ciphers breakdown for TLS certificates. Anything else is left to other tools.
