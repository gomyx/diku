# laqev

laqev exists because hour survey on measured quantities kept going wrong in our scripts.

laqev - hour survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx laqev sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
laqev [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
laqev [note] quantity #2: dimensionless ratios still need a stated base to compare
laqev [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
laqev [note] quantity #4: the abbreviation m can mean metre or minute depending on con
laqev [note] quantity #5: US customary and imperial gallons differ by about 20 percent
laqev [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
laqev [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
laqev [pass] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

laqev only handles hour survey for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
