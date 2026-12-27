# apify-examples


Background and the direct-to-Google alternative: [pytrends is dead: 3 ways to get Google Trends data in 2026 (with code)](https://dev.to/datafabrik/pytrends-is-dead-3-ways-to-get-google-trends-data-in-2026-with-code-1i5i) on dev.to. No code at all? [Google Trends API free: the options in 2026](https://sheetsonar.com/google-trends-api-free) covers the no-script route, a Google Sheets formula.
One small, runnable script that calls the Data Fabrik Google Trends Actor on the Apify platform and writes the result to a CSV file.

| Script | Actor | What it does | Approximate cost per run |
|---|---|---|---|
| `google_trends_to_csv.py` | [Google Trends Scraper & API](https://apify.com/datafabrik/google-trends-scraper) | One call, one report per search line, flat rows written to `trends.csv` with pandas | $0.0025 per report on the free plan ($0.0010 on Gold); empty or failed searches are free |

Prices are those listed on the Actor page at the time of writing (October 2026); the Actor page is the reference.

The Google Flights and Google Hotels examples were removed in December 2026, when those two Actors were retired.

## Prerequisites

- An Apify account (there is a free plan) and its API token: **Apify Console → Settings → API & Integrations**.
- Python 3.9+: `pip install "apify-client>=3" pandas` (the script uses the typed `Run` object of client 3.x)

## The token

The script reads the token from the `APIFY_TOKEN` environment variable. It never asks for it as an argument and it is never written to a file in this repository.

```bash
# macOS / Linux
export APIFY_TOKEN=...
# Windows (PowerShell)
$env:APIFY_TOKEN = "..."
```

If the variable is missing, the script stops with a clear message before calling anything.

## Usage

```bash
# Google Trends: one report per argument; "a, b" compares up to 5 terms on the same scale
python google_trends_to_csv.py "bitcoin, ethereum" "solar panels" --geo US --range "today 12-m"
```

## What the Actor returns

Google Trends values are Google's relative interest (0–100 for the terms, place and period of the report), not absolute search volumes.

The field names used in the script (`searchTerms`, `outputLayout`…) are documented on the Actor page.

## License

MIT, see `LICENSE`.
