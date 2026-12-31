# zuran

zuran is a Python utility that inspects email addresses and headers for mailbomb sanity issues and returns a precise exit code.

zuran - mailbomb sanity for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m zuran sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
zuran [repair] address #1: the local part is case-sensitive by spec but almost never in
zuran [pass] address #2: a valid syntax says nothing about whether the mailbox exists
zuran [pass] address #3: display names with commas must be quoted
zuran [pass] address #4: plus addressing (user+tag) is supported by many providers bu
zuran [pass] address #5: header lines must be folded under 998 characters
zuran [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
zuran [note] address #7: the local part is case-sensitive by spec but almost never in
zuran [note] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zuran only handles mailbomb sanity for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

zuran only handles mailbomb sanity for email addresses and headers. Anything else is left to other tools.
