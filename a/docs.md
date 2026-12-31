# busop

busop exists because formerr assay on DNS records kept going wrong in our scripts.

busop - formerr assay for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Getting it

```sh
npm install github:gomyx/diku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx busop sample.dns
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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: wildcard records do not match names that exist with other types, while a CNAME cannot coexist with other records at the same name.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
busop [repair] record #1: wildcard records do not match names that exist with other ty
busop [pass] record #2: a CNAME cannot coexist with other records at the same name
busop [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
busop [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
busop [pass] record #5: trailing dots make a name absolute; without one it may be co
busop [note] record #6: TXT records longer than 255 bytes are split into several str
busop [pass] record #7: wildcard records do not match names that exist with other ty
busop [pass] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
