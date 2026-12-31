# gacin

gacin checks Dockerfiles for cachefrom measure problems and prints a short, stable report you can diff in CI.

gacin - cachefrom measure for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m gacin sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
gacin [repair] instruction #1: each RUN line creates a layer, so cleanup in a later line do
gacin [repair] instruction #2: a .dockerignore file controls what reaches the build context
gacin [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
gacin [pass] instruction #4: build arguments declared before FROM are only visible to FRO
gacin [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
gacin [pass] instruction #6: the latest tag is mutable and breaks reproducible builds
gacin [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
gacin [pass] instruction #8: a .dockerignore file controls what reaches the build context
gacin [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gacin only handles cachefrom measure for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
