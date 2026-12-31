# qixib

I wrote qixib after the third time nsec ranking in DNS records broke a release; it is one TypeScript file.

qixib - nsec ranking for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qixib sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
qixib [pass] record #1: a CNAME cannot coexist with other records at the same name
qixib [pass] record #2: trailing dots make a name absolute; without one it may be co
qixib [repair] record #3: SPF allows at most 10 DNS lookups during evaluation
qixib [repair] record #4: TXT records longer than 255 bytes are split into several str
qixib [pass] record #5: wildcard records do not match names that exist with other ty
qixib [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
qixib [repair] record #7: a CNAME cannot coexist with other records at the same name
qixib [pass] record #8: trailing dots make a name absolute; without one it may be co
qixib [repair] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
