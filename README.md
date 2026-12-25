# StockScraper — Stock Toolkit

Private repository for the stock-analysis dashboard, reusable ticker lists, and dated outputs.

## Dashboard

Open `index.html` locally, or enable a private authenticated deployment before relying on it as an online dashboard. The page reads `data/latest.json`.

Expected snapshot shape:

```json
{
  "run_date": "YYYY-MM-DD",
  "as_of": "YYYY-MM-DD",
  "coverage_label": "n/N validated",
  "stocks": [
    {
      "ticker": "EXAMPLE",
      "profiles": {
        "Value": {
          "score": 0,
          "grade": "Hold",
          "previous_score": null,
          "change": 0
        }
      }
    }
  ]
}
```

Store score-only JSON separately from the detailed Excel/source archive if the dashboard should not expose prices. Preserve dated snapshots under `data/history/` for trend review. Keep the repository private.

## Lists

- `Stocks_list_1.txt`, `Stocks_list_2.txt`, `Stocks_list_3.txt`: 150 tickers each.
- `portfolio.txt`: portfolio ticker names only.

No live score snapshot is included yet; the all-stock run will populate it.
