# jafuq

I wrote jafuq after the third time resume triage in TLS certificates broke a release; it is one Python file.

jafuq - resume triage for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m jafuq sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
jafuq [note] certificate #1: public certificate lifetimes are capped and keep getting sho
jafuq [repair] certificate #2: intermediate certificates must be sent by the server; client
jafuq [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
jafuq [repair] certificate #4: the subject CN is ignored by modern clients when a SAN exten
jafuq [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
jafuq [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
jafuq [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jafuq only handles resume triage for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
