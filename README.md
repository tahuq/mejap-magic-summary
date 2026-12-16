# mejap-magic-summary

mejap-magic-summary validates media types for magic summary and reports problems in a stable, sortable format.

Magic summary checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about magic summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/mejap-magic-summary/releases) and [wiki](https://github.com/tahuq/mejap-magic-summary/wiki)

## The problem

Edge cases drive this project. Example one: file extensions map to types differently across operating systems. Example two: multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/mejap-magic-summary
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx mejap-magic-summary sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Parameters like charset are part of the media type and change its meaning.
- Type and subtype are case-insensitive, parameter values may not be.
- Application/octet-stream is the safe default for unknown binary data.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[WARN] mejap-magic-summary type=1 file extensions map to types differently across operating sy
[WARN] mejap-magic-summary type=2 multipart boundaries must not appear inside any part body
[FIXABLE] mejap-magic-summary type=3 browsers sniff content and may ignore a declared type unless
[FIXABLE] mejap-magic-summary type=4 parameters like charset are part of the media type and chang
[OK] mejap-magic-summary type=5 type and subtype are case-insensitive, parameter values may 
[WARN] mejap-magic-summary type=6 application/octet-stream is the safe default for unknown bin
[WARN] mejap-magic-summary type=7 file extensions map to types differently across operating sy
[WARN] mejap-magic-summary type=8 multipart boundaries must not appear inside any part body
[OK] mejap-magic-summary type=9 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
