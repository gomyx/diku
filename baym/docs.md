# mulev

mulev checks email addresses and headers for smarthost rollup problems and prints a short, stable report you can diff in CI.

mulev - smarthost rollup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mulev sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
mulev [note] address #1: header lines must be folded under 998 characters
mulev [repair] address #2: display names with commas must be quoted
mulev [note] address #3: a valid syntax says nothing about whether the mailbox exists
mulev [note] address #4: internationalized addresses need SMTPUTF8 support end to end
mulev [pass] address #5: the local part is case-sensitive by spec but almost never in
mulev [pass] address #6: plus addressing (user+tag) is supported by many providers bu
mulev [repair] address #7: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
