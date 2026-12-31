# wugit

I wrote wugit after the third time satisfies overview in version strings broke a release; it is one TypeScript file.

wugit - satisfies overview for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wugit sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
wugit [pass] version #1: leading zeros in numeric fields are invalid
wugit [repair] version #2: a leading v is common in tags but not part of the semver gra
wugit [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
wugit [pass] version #4: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wugit only handles satisfies overview for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
