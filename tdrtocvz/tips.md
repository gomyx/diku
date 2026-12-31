# nigup

I wrote nigup after the third time schemeless leak in URLs broke a release; it is one Python file.

nigup - schemeless leak for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Running it

```sh
python -m nigup sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form.

## Sample output

```
nigup [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
nigup [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
nigup [note] URL #3: query parameter order is not significant to most servers but
nigup [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
nigup [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nigup [repair] URL #6: internationalized domain names are compared in punycode form
nigup [note] URL #7: default ports (80, 443) are usually dropped in canonical for
nigup [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
