# curuw

This repository holds curuw, a dependency-free Python helper that makes tag lint on Git repositories predictable.

curuw: compact git utility for tag lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tag lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/curuw/releases) and [wiki](https://github.com/fehoz/curuw/wiki)

## Usage

```sh
python -m curuw input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because merged branches are not always deleted on the remote. A related trap is that tags can be lightweight or annotated, with different metadata.

## Install

```sh
pip install git+https://github.com/fehoz/curuw
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Branch names can contain slashes, which look like paths.
- Commit dates and author dates differ after a rebase.
- Default branch names vary between main, master and others.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N refs |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Merged branches are not always deleted on the remote. Tags can be lightweight or annotated, with different metadata. Branch names can contain slashes, which look like paths. Commit dates and author dates differ after a rebase. Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on.

## Example report

```
curuw: ref 1: fix - merged branches are not always deleted on the remote
curuw: ref 2: fix - tags can be lightweight or annotated, with different metadat
curuw: ref 3: ok - branch names can contain slashes, which look like paths
curuw: ref 4: ok - commit dates and author dates differ after a rebase
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
