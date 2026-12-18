<p align="center">
  <img src="assets/banner.svg" alt="Cloud Forensics Log Preservation Checker banner" width="1280">
</p>

<h1 align="center">Cloud Forensics Log Preservation Checker</h1>

<p align="center"><strong>Check declared cloud-forensic readiness for log preservation: retention, immutability, cross-account centralisation, clock sync and legal-hold process. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Cloud logs expire quietly. Preserve them before the incident. This tool turns a declared cloud account posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: digital forensics.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 cloud_forensics_log_preservation_checker.py examples/sample-hardened.json
python3 cloud_forensics_log_preservation_checker.py examples/sample-exposed.json --format json
python3 cloud_forensics_log_preservation_checker.py examples/sample-critical.json --format csv --output report.csv
python3 cloud_forensics_log_preservation_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "cloud_accounts": [
    {"id": "cloud-account-1", "criticality": "critical",
     "retention_covers_dwell_time": true, "logs_immutable": false}
  ]
}
```

Each cloud account declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `retention_covers_dwell_time` | critical | 20 | Log retention shorter than dwell time |
| `logs_immutable` | critical | 18 | Logs not immutable |
| `centralised_collection` | high | 14 | Logs not centralised |
| `clock_sync_verified` | high | 12 | Clock basis not verified |
| `legal_hold_process` | high | 12 | No legal-hold process |
| `export_format_preserved` | medium | 10 | Original log format not preserved |
| `access_to_logs_audited` | medium | 8 | Log access not audited |
| `preservation_tested` | low | 6 | Preservation never tested |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
