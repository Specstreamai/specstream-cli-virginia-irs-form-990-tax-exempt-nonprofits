# Virginia IRS Form 990 Tax Exempt Nonprofits CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US IRS Form 990 Nonprofit Registry v2 Directory** (1,982,438 total rows across US IRS Form 990 tax exempt nonprofit organization lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Virginia IRS Form 990 Tax Exempt Nonprofits"
```

## Sample Schema

Columns: `org_name`, `ein`, `sub_label`, `cause_label`, `ntee_code`, `city`, `state_name`, `ruling_year`, `revenue_display`, `assets_display`, `tax_period`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-nonprofit-990-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
