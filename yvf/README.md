# rejip

rejip checks color values for lightness glance problems and prints a short, stable report you can diff in CI.

rejip - lightness glance for color values, in Python


## Links

- [Releases](https://github.com/gomyx/diku/releases) and [wiki](https://github.com/gomyx/diku/wiki)

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m rejip sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/diku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
rejip [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
rejip [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
rejip [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
rejip [repair] color #4: named CSS colors differ slightly from X11 names with the sam
rejip [pass] color #5: alpha may be written as 0-1 or as a percentage
rejip [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
rejip [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
rejip [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
rejip [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rejip only handles lightness glance for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
