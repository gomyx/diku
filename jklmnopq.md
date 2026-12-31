# zevas

zevas exists because tld rollup on URLs kept going wrong in our scripts.

zevas - tld rollup for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m zevas sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
zevas [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zevas [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
zevas [note] URL #3: default ports (80, 443) are usually dropped in canonical for
zevas [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
zevas [pass] URL #5: internationalized domain names are compared in punycode form
zevas [pass] URL #6: query parameter order is not significant to most servers but
zevas [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zevas [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
zevas [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zevas only handles tld rollup for URLs. Anything else is left to other tools.
