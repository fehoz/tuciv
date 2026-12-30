# jukiq

This repository holds jukiq, a dependency-free TypeScript helper that makes path trace on environment files predictable.

jukiq: compact env utility for path trace (typescript)


## Links

- [Releases](https://github.com/fehoz/tuciv/releases) and [wiki](https://github.com/fehoz/tuciv/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and .env files have no single standard for quoting or escaping.

## Usage

```sh
npx jukiq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/tuciv
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific.

## Example report

```
jukiq: variable 1: fix - secrets end up in .env files that get committed
jukiq: variable 2: warn - .env files have no single standard for quoting or escaping
jukiq: variable 3: ok - export prefixes are accepted by some loaders and not others
jukiq: variable 4: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

jukiq only handles path trace for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
