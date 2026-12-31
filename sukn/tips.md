# berud

berud is a TypeScript utility that inspects YAML documents for parent measure issues and returns a precise exit code.

berud - parent measure for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Running it

```sh
npx berud sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
berud [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
berud [note] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
berud [pass] document #3: tabs are not allowed for indentation, only spaces
berud [note] document #4: a document can hold several streams separated by ---
berud [note] document #5: anchors and aliases can expand exponentially (the billion la
berud [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
berud [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
