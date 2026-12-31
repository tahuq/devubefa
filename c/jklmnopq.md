# boqaz

boqaz exists because replicas roster on Dockerfiles kept going wrong in our scripts.

boqaz - replicas roster for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m boqaz sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
boqaz [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
boqaz [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
boqaz [note] instruction #3: the latest tag is mutable and breaks reproducible builds
boqaz [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
boqaz [pass] instruction #5: a .dockerignore file controls what reaches the build context
boqaz [repair] instruction #6: build arguments declared before FROM are only visible to FRO
boqaz [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
boqaz [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
boqaz [repair] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
