# paluw

Lint-style copyright watch checks for image metadata, implemented in Python with zero dependencies.

Copyright watch checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/paluw/releases) and [wiki](https://github.com/tahuq/paluw/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/paluw
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m paluw sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: resizing tools often drop metadata silently; and separately, XMP and IPTC can hold conflicting values for the same field.

## Checks

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[FIXABLE] paluw tag=1 resizing tools often drop metadata silently
[OK] paluw tag=2 XMP and IPTC can hold conflicting values for the same field
[OK] paluw tag=3 metadata can leak location and device details when images ar
[OK] paluw tag=4 EXIF date-times have no time zone unless the offset tags are
[WARN] paluw tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] paluw tag=6 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

paluw only handles copyright watch for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
