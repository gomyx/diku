# foxak

foxak is a Python utility that inspects geographic coordinates for slippy scorecard issues and returns a precise exit code.

foxak - slippy scorecard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m foxak sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
foxak [repair] point #1: ring winding order matters in GeoJSON RFC 7946
foxak [note] point #2: WGS84 and web mercator coordinates look alike but are not in
foxak [note] point #3: polygons that cross the antimeridian need special handling
foxak [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
foxak [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
foxak [pass] point #6: degrees-minutes-seconds strings use several symbol conventio
foxak [repair] point #7: ring winding order matters in GeoJSON RFC 7946
foxak [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

foxak only handles slippy scorecard for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
