# qahec

qahec validates locale identifiers for unit audit and reports problems in a stable, sortable format.

Unit audit checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/qahec/releases) and [wiki](https://github.com/tahuq/qahec/wiki)

## The problem

Fallback chains decide what a user sees when a translation is missing. That alone justifies a check. Add the fact that script subtags like zh-Hant matter more than region for Chinese.

## Quick start

```sh
python -m qahec sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.

## Setup

```sh
pip install git+https://github.com/tahuq/qahec
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] qahec locale=1 fallback chains decide what a user sees when a translation i
[FIXABLE] qahec locale=2 script subtags like zh-Hant matter more than region for Chin
[OK] qahec locale=3 number formatting swaps comma and period between locales
[OK] qahec locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qahec only handles unit audit for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest locale that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
