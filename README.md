# tender-tracker

Collects new World Bank procurement notices for Rwanda, Kenya, Uganda, Tanzania, Burundi and DR Congo, keeps the open ones about data work (data, statistics, survey, evaluation, ICT, digital, ...), saves them as CSV/Parquet and emails them to the team twice a week.

## Quick start (any computer, Python 3.10+)

```bash
git clone https://github.com/Moise64/tender-tracker.git && cd tender-tracker
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export PYTHONPATH=src                                  # Windows PowerShell: $env:PYTHONPATH="src"
python -m pytest -q                                    # 11 tests, no network needed
cp .env.example .env                                   # then fill it in (never commit it)

python -m tender_tracker run --no-email --no-state -v  # first live look: no email, no state
python -m tender_tracker backfill --days 365           # history for the monthly chart
python -m tender_tracker monthly                       # outputs/monthly-counts.{csv,png}
python -m tender_tracker run                           # the real run: CSV + email
```

Offline demo (no internet): add `--fixture tests/fixtures/synthetic-notices.json`.

## Folder layout (worldbank/template)
`src/` code · `data/raw-data/` raw API responses · `data/derived-datasets/` master file and state · `outputs/` CSV/Parquet/charts · `docs/` notes · `notebooks/` · `tests/`

`outputs/demo-synthetic/` holds sample files made from **invented** records, only to show the format. Real outputs appear in `outputs/` after a live run.

## Scheduling
`.github/workflows/tender-tracker.yml` runs Monday and Thursday at 05:00 UTC. In the GitHub repo: Settings, Secrets and variables, Actions, and add `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_TO`. Use "Run workflow" to test it. Cron alternative: `0 7 * * 1,4 cd /path/tender-tracker && PYTHONPATH=src .venv/bin/python -m tender_tracker run`.

## Output columns
notice_id, title, notice_type, country, project_name, project_id, buyer, category, published, deadline, url, matched_keywords, source

See `docs/design-notes.md` for design choices and what to verify on the first live run.
