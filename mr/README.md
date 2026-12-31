# xaxal

xaxal checks geographic coordinates for lambert recap problems and prints a short, stable report you can diff in CI.

xaxal - lambert recap for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m xaxal sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
xaxal [note] point #1: polygons that cross the antimeridian need special handling
xaxal [note] point #2: WGS84 and web mercator coordinates look alike but are not in
xaxal [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
xaxal [repair] point #4: ring winding order matters in GeoJSON RFC 7946
xaxal [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
xaxal [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
xaxal [note] point #7: polygons that cross the antimeridian need special handling
xaxal [note] point #8: WGS84 and web mercator coordinates look alike but are not in
xaxal [note] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
