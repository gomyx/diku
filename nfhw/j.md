# qebeh

I wrote qebeh after the third time poodle recap in TLS certificates broke a release; it is one Python file.

qebeh - poodle recap for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m qebeh sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
qebeh [repair] certificate #1: intermediate certificates must be sent by the server; client
qebeh [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
qebeh [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
qebeh [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
qebeh [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
qebeh [pass] certificate #6: public certificate lifetimes are capped and keep getting sho
qebeh [pass] certificate #7: intermediate certificates must be sent by the server; client
qebeh [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qebeh only handles poodle recap for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
