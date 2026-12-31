# vamex

vamex exists because volt glance on measured quantities kept going wrong in our scripts.

vamex - volt glance for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Running it

```sh
npx vamex sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
vamex [pass] quantity #1: dimensionless ratios still need a stated base to compare
vamex [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
vamex [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
vamex [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
vamex [note] quantity #5: the abbreviation m can mean metre or minute depending on con
vamex [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
