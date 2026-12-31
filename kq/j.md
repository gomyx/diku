# cotoj

I wrote cotoj after the third time aead verdict in TLS certificates broke a release; it is one Python file.

cotoj - aead verdict for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cotoj sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
cotoj [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
cotoj [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
cotoj [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
cotoj [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
cotoj [note] certificate #5: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cotoj only handles aead verdict for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
