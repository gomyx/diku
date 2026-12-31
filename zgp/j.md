# nucuf

I wrote nucuf after the third time ampm measure in dates and durations broke a release; it is one TypeScript file.

nucuf - ampm measure for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Running it

```sh
npx nucuf sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
nucuf [repair] timestamp #1: adding a month to January 31 has no single right answer
nucuf [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
nucuf [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
nucuf [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
nucuf [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
nucuf [pass] timestamp #6: the IANA time zone database changes several times a year
nucuf [note] timestamp #7: adding a month to January 31 has no single right answer
nucuf [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
nucuf [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
