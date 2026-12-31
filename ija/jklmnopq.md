# mosof

I wrote mosof after the third time graticule rollup in geographic coordinates broke a release; it is one Python file.

mosof - graticule rollup for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mosof sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
mosof [repair] point #1: ring winding order matters in GeoJSON RFC 7946
mosof [repair] point #2: polygons that cross the antimeridian need special handling
mosof [pass] point #3: distance on a sphere is not Euclidean; haversine is the usua
mosof [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
mosof [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
mosof [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
mosof [pass] point #7: ring winding order matters in GeoJSON RFC 7946
mosof [note] point #8: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
