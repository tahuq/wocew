# wocew

wocew validates HTML pages for heading order and reports problems in a stable, sortable format.

Heading order checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about heading order
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wocew/releases) and [wiki](https://github.com/tahuq/wocew/wiki)

## Setup

```sh
npm install github:tahuq/wocew
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wocew sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: browsers repair broken markup differently than strict parsers. Example two: inline event handlers block a strict content security policy.

## Checks

- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[OK] wocew page=1 browsers repair broken markup differently than strict parser
[OK] wocew page=2 inline event handlers block a strict content security policy
[OK] wocew page=3 a canonical link only helps when it points to a reachable pa
[OK] wocew page=4 the lang attribute affects hyphenation and screen reader voi
[OK] wocew page=5 relative links resolve against the base element when one is 
[WARN] wocew page=6 heading levels are often skipped, which hurts navigation for
[OK] wocew page=7 browsers repair broken markup differently than strict parser
[OK] wocew page=8 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
