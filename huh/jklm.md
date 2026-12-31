# laxin

laxin checks TOML files for crlf verdict problems and prints a short, stable report you can diff in CI.

laxin - crlf verdict for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m laxin sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
laxin [repair] table #1: dotted keys and table headers can define the same table in c
laxin [repair] table #2: integers are 64-bit, so larger values must be strings
laxin [pass] table #3: local date-times carry no offset and are easy to misread as 
laxin [note] table #4: inline tables cannot span multiple lines in TOML 1.0
laxin [note] table #5: a table cannot be defined twice, even with the same keys
laxin [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
laxin [note] table #7: dotted keys and table headers can define the same table in c
laxin [pass] table #8: integers are 64-bit, so larger values must be strings
laxin [pass] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

laxin only handles crlf verdict for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
