# xivix

xivix exists because redefine sample on TOML files kept going wrong in our scripts.

xivix - redefine sample for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xivix sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys.

## Sample output

```
xivix [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
xivix [note] table #2: local date-times carry no offset and are easy to misread as 
xivix [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
xivix [note] table #4: dotted keys and table headers can define the same table in c
xivix [note] table #5: integers are 64-bit, so larger values must be strings
xivix [pass] table #6: a table cannot be defined twice, even with the same keys
xivix [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
xivix [repair] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
