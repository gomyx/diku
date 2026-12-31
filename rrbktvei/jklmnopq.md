# hulak

hulak exists because furlong overview on measured quantities kept going wrong in our scripts.

hulak - furlong overview for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hulak sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
hulak [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
hulak [note] quantity #2: US customary and imperial gallons differ by about 20 percent
hulak [note] quantity #3: the abbreviation m can mean metre or minute depending on con
hulak [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
hulak [pass] quantity #5: dimensionless ratios still need a stated base to compare
hulak [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
hulak [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
hulak [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
hulak [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
