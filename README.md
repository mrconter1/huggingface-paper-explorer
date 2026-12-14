# HuggingFace Paper Explorer

Browse the top AI papers from [HuggingFace Daily Papers](https://huggingface.co/papers) over longer time ranges than a single day, and see which title terms are trending.

**Live site: [huggingface-paper-explorer.vercel.app](https://huggingface-paper-explorer.vercel.app/)**

<p align="center">
  <img src="https://github.com/user-attachments/assets/df7b938a-46c4-492e-9769-82cc97ccfb00" alt="HuggingFace Paper Explorer Screenshot" width="600" style="max-width: 100%; margin: 20px 0;" />
</p>

## What it does

HuggingFace shows the papers of one day at a time. This site collects them in a database so you can:

- List papers for Today, 3 Days, Week, Month, Year or All, sorted by upvotes, with paging
- Open a Trends view that counts words and word pairs in paper titles over time and shows which terms are growing

All paper data and content belong to their authors and HuggingFace; this is only another view of it.

## How it works

- **Database:** papers are stored in a Turso (libSQL) table `papers`.
- **Backfill:** `backfill.py` scrapes `huggingface.co/papers?date=...` day by day (about three years back by default) and inserts the rows.
- **Daily sync:** `gas-sync.js` is a Google Apps Script that re-scrapes the last 30 days on a daily trigger. Setup steps are in the comment at the top of the file.
- **Web app:** a Next.js app (`app/`) with two API routes, `/api/papers` and `/api/trends`, that read from the database. If the database has no rows for a date range, `/api/papers` falls back to scraping HuggingFace directly.
- **Command-line trends:** `trends.py` prints the fastest growing title terms (for example `python trends.py --months 6`).

## Run locally

Create `.env.local` in the repo root:

```
TURSO_DATABASE_URL=libsql://your-database.turso.io
TURSO_AUTH_TOKEN=your-token
```

Fill the database (optional; safe to re-run, already stored rows are skipped):

```bash
pip install requests beautifulsoup4 python-dotenv
python backfill.py                      # from today and backwards
python backfill.py --from 2025-01-01    # start from a given date
```

Start the web app:

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Layout

```
app/              Next.js app: page, dashboard component, API routes, db client
backfill.py       one-off scraper that fills the Turso database
gas-sync.js       Google Apps Script for the daily sync
trends.py         title term trend report on the command line
```

## Feedback

Issues and suggestions are welcome in the GitHub issue tracker.
