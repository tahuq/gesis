# gesis

A tiny TypeScript checker: meta viewport for HTML pages, readable in one sitting.

Meta viewport checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/gesis/releases)
- [Wiki](https://github.com/tahuq/gesis/wiki)

## Setup

```sh
npm install github:tahuq/gesis
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gesis sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: heading levels are often skipped, which hurts navigation for screen readers.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.
- Relative links resolve against the base element when one is present.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers.

## Example run

```
[WARN] gesis page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] gesis page=2 heading levels are often skipped, which hurts navigation for
[OK] gesis page=3 the lang attribute affects hyphenation and screen reader voi
[WARN] gesis page=4 inline event handlers block a strict content security policy
[WARN] gesis page=5 relative links resolve against the base element when one is 
[FIXABLE] gesis page=6 browsers repair broken markup differently than strict parser
[FIXABLE] gesis page=7 a canonical link only helps when it points to a reachable pa
[OK] gesis page=8 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- No release yet.
