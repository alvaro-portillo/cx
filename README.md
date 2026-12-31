# cx

A command-line tool that scans a codebase and reports complexity smells.

It is written in [Blood](https://github.com/anomalyco/blood). It works on any
project and any language: the core checks are text-based.

## What it reports

- `long_file`: files longer than 500 lines.
- `long_function`: functions spanning more than 60 lines.
- `high_complexity`: functions with cyclomatic complexity above 10.
- `deep_nesting`: blocks nested more than 6 levels.
- `repeated_block`: a 6-line block that appears more than once.

Each finding includes a file, a line, a detail, and a suggestion.

## Usage

```sh
cx <folder>
```

The tool prints a JSON array of findings to stdout.

```sh
cx /path/to/project > findings.json
```

## Build

```sh
blood build
```

The binary is `cx`.

## Design

cx is a reporter. It does not edit files. An AI assistant reads the JSON and
applies the changes one at a time, then re-runs its tests.
