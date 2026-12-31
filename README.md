# service-catalog-audit

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check service-catalog-audit`. This repository is archived.

Audit service catalog entries for ownership, tier, runbook, and dependency gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `unknown-owner` | high | Service owner is missing | Assign an accountable owning team |
| `missing-tier` | medium | Service tier is missing | Declare criticality tier for operations |
| `missing-runbook` | low | Service runbook is missing | Attach a runbook for incident response |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/service-catalog-audit.git
cd service-catalog-audit
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
service checkout owner: unknown tier: missing runbook: none dependency payments
```

```bash
service-catalog-audit examples/sample.txt
```

```text
# service-catalog-audit report

Risk level: **high**
Risk score: `9`
Records scanned: `1`

## Findings

- **high** `unknown-owner` in `line:1`: service owner is missing
  Recommendation: Assign an accountable owning team.
- **medium** `missing-tier` in `line:1`: service tier is missing
  Recommendation: Declare criticality tier for operations.
- **low** `missing-runbook` in `line:1`: service runbook is missing
  Recommendation: Attach a runbook for incident response.
```

A record that passes every check looks like this:

```text
service checkout owner commerce tier 1 runbook https://runbooks/checkout dependency payments
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/service_catalog_audit/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
