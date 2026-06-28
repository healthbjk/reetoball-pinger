# reetoball-pinger

A scheduler-only companion to the (private) **SuperSurvivor** app. Its single
GitHub Actions workflow polls the app's stats-ingestion endpoint **once a
minute during NFL game windows**, so fantasy scores update near-live during
games — without paying for a more frequent serverless cron.

It contains **no application code and no plaintext secrets**. The ingestion
token is stored as an encrypted GitHub Actions secret (`INGEST_SECRET`). This
repo is public only so Actions minutes are unlimited; the app itself stays
private.

Game windows are in `.github/workflows/live-poll.yml` (UTC, covering EDT+EST).
Trigger a manual test from the Actions tab → **live-poll** → *Run workflow*.
