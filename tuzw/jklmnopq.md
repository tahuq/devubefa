# wufen

wufen checks geographic coordinates for sinusoid outline problems and prints a short, stable report you can diff in CI.

wufen - sinusoid outline for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/devubefa/releases) and [wiki](https://github.com/tahuq/devubefa/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m wufen sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/tahuq/devubefa
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
wufen [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
wufen [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
wufen [pass] point #3: distance on a sphere is not Euclidean; haversine is the usua
wufen [note] point #4: ring winding order matters in GeoJSON RFC 7946
wufen [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
wufen [pass] point #6: polygons that cross the antimeridian need special handling
wufen [note] point #7: WGS84 and web mercator coordinates look alike but are not in
wufen [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wufen only handles sinusoid outline for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
