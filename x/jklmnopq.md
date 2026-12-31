# katiw

I wrote katiw after the third time weekend lineage in dates and durations broke a release; it is one TypeScript file.

katiw - weekend lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx katiw sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
katiw [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
katiw [pass] timestamp #2: the IANA time zone database changes several times a year
katiw [pass] timestamp #3: adding a month to January 31 has no single right answer
katiw [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
katiw [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
katiw [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
katiw [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
katiw [note] timestamp #8: the IANA time zone database changes several times a year
katiw [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
