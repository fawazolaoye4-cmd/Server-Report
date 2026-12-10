# server-report

Reads server inventory data from `servers.json`, summarizes running and stopped servers, flags servers missing an `owner` tag or running at 80%+ CPU, prints a summary to the terminal, and writes `report.csv`.

## Run
```bash
python3 inventory.py