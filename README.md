# StockBot: daily Finviz screener report by email

A small personal research tool. A FastAPI app runs a Finviz stock screen each weekday, draws an intraday chart for every stock it finds, puts the charts into a PDF and emails the report. It is a screening aid, not trading advice.

## How it works

1. At 15:30 Stockholm time, Monday to Friday (shortly after the US market opens), APScheduler starts the daily job.
2. The job calls the Finviz Screener API on RapidAPI with the filters `cap_small`, `sh_relvol_o3` (relative volume above 3) and `ta_perf_dup` (up today), sorted by daily change, and keeps the first 19 rows.
3. For each ticker it downloads five days of hourly prices from Yahoo Finance (`yfinance`) and draws a candlestick and volume chart with Plotly.
4. It builds a PDF with FPDF (one page per stock with chart, daily change, market cap, volume and relative volume, plus a summary page) and sends it as an attachment through Mailjet.

## Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /generate-report` | Run the full job now and send the email |
| `GET /test-stocks` | Return the screener results without charts |
| `GET /test-finviz` | Check the RapidAPI connection |
| `GET /test-chart/{symbol}`, `GET /test-single/{symbol}` | Build a chart or a one-stock PDF |
| `GET /test-email` | Send a test email |
| `GET /check-env` | Show which email settings are set |

## Tech stack

Python, FastAPI, Uvicorn, APScheduler, pandas, yfinance, Plotly with Kaleido, FPDF, Mailjet, RapidAPI Finviz Screener.

## Run it

```bash
pip install -r requirements.txt pytz
uvicorn main:app --reload
```

Environment variables (in `.env` or the host's config): `RAPIDAPI_KEY`, `MAILJET_API_KEY`, `MAILJET_API_SECRET`, `MAIL_FROM`, `PERSONAL_EMAIL` (the recipient).

## Limitations

- The scheduler runs inside the web process, so the job only fires while the app is running.
- `pytz` is imported but missing from `requirements.txt`.
- The repository name mentions Heroku, but there is no `Procfile`; add one (for example `web: uvicorn main:app --host 0.0.0.0 --port $PORT`) to deploy there.
