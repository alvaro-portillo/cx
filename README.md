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
- `nested_loops`: a loop containing another loop (potential O(n^2)).
- `linear_search_in_loop`: a linear search (contains/find/indexOf) inside a loop (potential O(n^2)).
- `sort_in_loop`: a sort call inside a loop (potential O(n^2 log n)).
- `string_concat_in_loop`: string concatenation inside a loop (potential O(n^2)).
- `high_cognitive_complexity`: functions with cognitive complexity above 15.
- `recursion`: functions that call themselves.
- `long_parameter_list`: functions taking more than 5 parameters.
- `unused_variable`: a declared variable that is never referenced.
- `dead_code`: statements after return/break/continue/throw that are unreachable.
- `magic_number`: numeric literals of 3+ digits that should be named constants.

Analysis is token-aware: cx uses a lexer (`syntax`) to identify keywords and
string/number tokens, so keywords appearing inside strings or comments no
longer produce false positives. Findings are atomic (one per statement/line)
and include the containing function and a source snippet.

Each finding includes a file, a line, a detail, a suggestion, a severity
(low, medium, or high), a confidence (how sure cx is), the containing
function (for grouping), a dependents count (how many files reference this
file), and a snippet of the source line.

## Exit codes

- `0`: no findings.
- `1`: one or more findings.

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
