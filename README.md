# folev

I wrote folev after the third time chain order in TLS certificates broke a release; it is one Python file.

folev - chain order for TLS certificates, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/folev
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m folev sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, public certificate lifetimes are capped and keep getting shorter.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
folev [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
folev [note] certificate #2: public certificate lifetimes are capped and keep getting sho
folev [note] certificate #3: intermediate certificates must be sent by the server; client
folev [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
folev [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
folev [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
folev [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
folev [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- main: work in progress.
