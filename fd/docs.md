# cofij

I wrote cofij after the third time iidfile review in Dockerfiles broke a release; it is one Python file.

cofij - iidfile review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cofij sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, a .dockerignore file controls what reaches the build context.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
cofij [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
cofij [pass] instruction #2: a .dockerignore file controls what reaches the build context
cofij [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
cofij [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
cofij [pass] instruction #5: build arguments declared before FROM are only visible to FRO
cofij [note] instruction #6: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cofij only handles iidfile review for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
