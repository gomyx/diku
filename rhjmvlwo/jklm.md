# wozov

wozov is a TypeScript utility that inspects version strings for plusbuild coverage issues and returns a precise exit code.

wozov - plusbuild coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx wozov sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence.

## Sample output

```
wozov [repair] version #1: leading zeros in numeric fields are invalid
wozov [repair] version #2: numeric pre-release identifiers compare numerically, others 
wozov [pass] version #3: pre-release versions sort before the release with the same c
wozov [note] version #4: a leading v is common in tags but not part of the semver gra
wozov [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
wozov [note] version #6: build metadata after + is ignored for precedence
wozov [note] version #7: leading zeros in numeric fields are invalid
wozov [note] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wozov only handles plusbuild coverage for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
