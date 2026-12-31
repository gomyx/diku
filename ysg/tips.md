# kapik

kapik exists because ampersand hotspot on YAML documents kept going wrong in our scripts.

kapik - ampersand hotspot for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kapik sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: a document can hold several streams separated by ---. Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
kapik [note] document #1: a document can hold several streams separated by ---
kapik [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
kapik [repair] document #3: anchors and aliases can expand exponentially (the billion la
kapik [repair] document #4: the Norway problem: unquoted NO, off and y become booleans u
kapik [pass] document #5: tabs are not allowed for indentation, only spaces
kapik [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kapik [note] document #7: a document can hold several streams separated by ---
kapik [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
kapik [repair] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
