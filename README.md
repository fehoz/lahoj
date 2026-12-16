# lahoj

lahoj grew out of a script I kept copying between projects to handle big watch in JSON documents.

lahoj: compact json utility for big watch (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about big watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/lahoj/releases) and [wiki](https://github.com/fehoz/lahoj/wiki)

## Install

```sh
npm install github:fehoz/lahoj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lahoj input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
lahoj: document 1: ok - deeply nested arrays can exhaust a recursive parser's stack
lahoj: document 2: ok - a UTF-8 byte order mark before the first brace breaks many s
lahoj: document 3: warn - key order is not significant, so canonical output needs an e
lahoj: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
lahoj: document 5: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
lahoj: document 6: ok - NaN and Infinity are not valid JSON even though JavaScript c
lahoj: document 7: fix - deeply nested arrays can exhaust a recursive parser's stack
lahoj: document 8: ok - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
