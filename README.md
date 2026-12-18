# Week 4 Individual API Pipeline

**Student ID:** `M2026201155`  
**Repository:** `de-w4-M2026201155`  
**DAG:** `week4_M2026201155`

## Setup

```bash
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Start the individual mock API in terminal 1:

```bash
python mock_api_w4.py 2026201155
```

Run the seven-day pipeline in terminal 2:

```bash
python -m src.pipeline 2026-11-01 2026-11-07
```

Repeat one day to verify idempotence:

```bash
python -m src.pipeline 2026-11-03 2026-11-03
```

Check row count in `gold/metrics.sqlite`; the count should remain unchanged after rerunning the same date.

## API discovery

```bash
curl -i "http://localhost:8000/v1/readings?date=2026-11-03&page=1&per_page=20"
curl -s "http://localhost:8000/v1/readings?date=2026-11-03&page=1&per_page=20" | jq '.items[0]'
```

## Airflow

Airflow is best installed in a compatible dedicated Python environment. Configure `dags/` as the Airflow DAG folder and make sure the project root is on `PYTHONPATH`. The DAG is `week4_M2026201155`, scheduled daily with catchup for 2026-11-01 through 2026-11-07. Test with:

```bash
airflow dags test week4_M2026201155 2026-11-03
```

For a full backfill, use the Airflow CLI supported by your installed Airflow version and the date range 2026-11-01 to 2026-11-07.

## Important

Do not commit `.env`, virtual environments, or secrets. Actual API metrics, log file, terminal screenshots, and Airflow UI evidence must be generated on the student's own computer. See `REPORT.md`, `DECISIONS.md`, and `AI_USAGE.md`.
