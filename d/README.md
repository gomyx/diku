# webud

webud checks geographic coordinates for radius sample problems and prints a short, stable report you can diff in CI.

webud - radius sample for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m webud sample.geo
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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: GeoJSON puts longitude before latitude, the reverse of most maps, while polygons that cross the antimeridian need special handling.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
webud [repair] point #1: GeoJSON puts longitude before latitude, the reverse of most 
webud [pass] point #2: polygons that cross the antimeridian need special handling
webud [note] point #3: WGS84 and web mercator coordinates look alike but are not in
webud [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
webud [pass] point #5: ring winding order matters in GeoJSON RFC 7946
webud [note] point #6: degrees-minutes-seconds strings use several symbol conventio
webud [repair] point #7: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
