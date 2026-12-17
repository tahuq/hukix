# hukix

Use hukix when you want depth count on XML documents to fail loudly in CI instead of quietly in production.

Depth count checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about depth count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/hukix/releases) and [wiki](https://github.com/tahuq/hukix/wiki)

## The problem

What goes wrong in practice: attribute order is not significant, so canonical form needs sorting; and separately, whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:tahuq/hukix
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx hukix sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Checks

- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- An XML declaration's encoding must match the actual bytes.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken elements; they are listed instead.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes.

## Example run

```
[WARN] hukix element=1 attribute order is not significant, so canonical form needs 
[FIXABLE] hukix element=2 whitespace between elements may or may not be significant
[WARN] hukix element=3 external entities can read local files if the parser resolve
[FIXABLE] hukix element=4 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] hukix element=5 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
