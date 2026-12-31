# vovev

vovev checks TLS certificates for notbefore sanity problems and prints a short, stable report you can diff in CI.

vovev - notbefore sanity for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vovev sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
vovev [repair] certificate #1: intermediate certificates must be sent by the server; client
vovev [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
vovev [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
vovev [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
vovev [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
vovev [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
