# qihob

qihob exists because sinusoid leak on geographic coordinates kept going wrong in our scripts.

qihob - sinusoid leak for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qihob sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
qihob [note] point #1: polygons that cross the antimeridian need special handling
qihob [note] point #2: degrees-minutes-seconds strings use several symbol conventio
qihob [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
qihob [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
qihob [note] point #5: ring winding order matters in GeoJSON RFC 7946
qihob [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
