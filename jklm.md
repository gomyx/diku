# fuzok

fuzok is a TypeScript utility that inspects dates and durations for stratum baseline issues and returns a precise exit code.

fuzok - stratum baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx fuzok sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
fuzok [note] timestamp #1: adding a month to January 31 has no single right answer
fuzok [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
fuzok [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
fuzok [repair] timestamp #4: the IANA time zone database changes several times a year
fuzok [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
fuzok [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
fuzok [note] timestamp #7: adding a month to January 31 has no single right answer
fuzok [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
fuzok [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fuzok only handles stratum baseline for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
