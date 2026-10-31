# SPCX_data — SpaceX (Nasdaq: SPCX) intraday trading dataset

Continuous collection of the most granular freely available market data for
SpaceX, which IPO'd on Nasdaq on **June 12, 2026** at $135/share under the
ticker **SPCX**.

## What gets collected

The collector picks its source automatically:

- **LSEG Data Platform** (preferred, tick-level) — used when LSEG credentials
  are configured. Every trade and quote, microsecond timestamps.
- **Yahoo Finance** (fallback, free) — 1-minute OHLCV bars when no LSEG
  credentials are present.

| Dataset | Path | Granularity | Source |
|---|---|---|---|
| Tick data (trades + quotes) | `data/ticks/SPCX_YYYY-MM-DD.csv` (one file per day) | every tick (`TRDPRC_1`, `TRDVOL_1`, `BID`, `ASK`) | LSEG (`lseg-data`, RIC `SPCX.O`) |
| OHLCV bars | `data/1min/SPCX_YYYY-MM-DD.csv` (one file per trading day) | 1 minute, incl. pre/post-market | Yahoo Finance via `yfinance` |
| Quote snapshots | `data/snapshots/SPCX_quotes.csv` | one sample per collector run (~15 min) | Yahoo Finance real-time quote |
| Perp candles | `data/perp/perp_<interval>_master.csv` | 1m, 30m, 1h, 1d | Hyperliquid `xyz:SPCX` via `candleSnapshot` |

Bar columns: `timestamp` (America/New_York), `open`, `high`, `low`, `close`, `volume`.

## Enabling LSEG tick collection

Two authentication modes, picked automatically:

**Locally, with LSEG Workspace running and logged in** — only the app key is
needed; the collector opens a *desktop session* through Workspace. Put the key
in a local `.env` file (gitignored, loaded automatically — see
[`.env.example`](.env.example)):

```bash
cp .env.example .env    # then edit .env and set LSEG_APP_KEY
python collect.py
```

Setting `LSEG_APP_KEY` as an environment variable works too and takes
precedence over `.env`.

**Headless (GitHub Actions)** — a desktop session is impossible on a cloud
runner, so a machine (service) account is required. In the repo:
**Settings → Secrets and variables → Actions → New repository secret**, add:

- `LSEG_APP_KEY` — your LSEG Data Platform app key
- `LSEG_MACHINE_ID` — your machine account ID (service account user)
- `LSEG_PASSWORD` — its password

In either mode the collector pulls full tick history for SPCX (RIC `SPCX.O`),
refreshing today plus the previous `LSEG_BACKFILL_DAYS` (default 2) calendar
days. Past days already on disk are never refetched, and missed days can be
backfilled by running once with a larger `LSEG_BACKFILL_DAYS`.

**Licensing warning:** exchange data agreements generally prohibit
redistributing raw tick data. Keep this repository **private** if you store
LSEG tick data in it, and check your subscription's storage terms.

## ⚠️ One-time activation step

GitHub Actions workflows can't be pushed with this repo's automation
credentials, so the workflow file lives at [`workflows/collect.yml`](workflows/collect.yml)
and must be moved into place once, manually:

1. In the GitHub web UI, open `workflows/collect.yml` and copy its contents.
2. Create a new file at **`.github/workflows/collect.yml`** (on the default
   branch) with that content and commit it.

Yahoo only keeps 1-minute bars for ~7 days, so do this **within a few days of
the June 12 IPO** to keep first-day trading data from expiring. After saving
the file you can also trigger an immediate run from the **Actions** tab
("Collect SPCX data" → "Run workflow").

## How it works

Yahoo Finance only retains 1-minute bars for the **trailing ~7 days**, so the
data must be harvested continuously or it is lost forever. A GitHub Actions
workflow (`.github/workflows/collect.yml`, staged at
[`workflows/collect.yml`](workflows/collect.yml)) runs `collect.py` on a
schedule:

- every 15 minutes around US regular trading hours (Mon–Fri),
- hourly during extended pre/post-market hours,
- a nightly catch-up run after the after-hours session closes.

Each run fetches the trailing 7 days of 1-minute bars and merges them into the
per-day CSVs, deduplicating by timestamp (newer fetches overwrite partial
in-progress bars). Runs are idempotent, and because each fetch covers 7 days,
the dataset stays gap-free even if the schedule misses runs for several days.

> **Note:** GitHub only triggers scheduled workflows from the repository's
> **default branch**, so the cron starts firing once this lands on `main`.
> You can also trigger a run manually from the Actions tab (`workflow_dispatch`).

## Running locally

```bash
pip install -r requirements.txt
python collect.py
```

`spcx_hl_api.py` is a one-shot Hyperliquid pull for ad-hoc windows, with
optional alignment of the perp against a stock CSV (`--stock`).
`SPCX_import.py` is an earlier per-day stock collector, superseded by
`collect.py`; both read `LSEG_APP_KEY` from the environment or `.env`.

## The perp series, and the pre-IPO window

`xyz:SPCX` on the trade[XYZ] HIP-3 dex launched **2026-05-17 22:00 UTC at
$180.00**, 26 days before the Nasdaq IPO, and converted in place to a standard
externally-priced perp at listing - one continuous series.

1m collection only started 2026-06-11 00:58, so for months the archive held
none of that pre-IPO price discovery. `candleSnapshot` serves ~5000 candles per
interval, which at 1h is ~208 days, so the launch was still reachable until
about **2026-12-11** and no later. It was backfilled 2026-10-30:

| interval | rows | from | pre-IPO candles |
| --- | --- | --- | --- |
| 1m | 203,530 | 2026-06-11 00:58 | 0 (window is 3.5 d) |
| 30m | 5,001 | 2026-07-18 06:30 | 0 (window is 104 d) |
| 1h | 3,973 | **2026-05-17 22:00** | **602** |
| 1d | 167 | **2026-05-17 00:00** | **26** |

Over the pre-IPO window the perp opened at $180.00, ran to $230.00 within a
day, and traded down to $153.33 before the $135 IPO print. The 1h series was
cross-checked against the existing 1m master over all 3,393 overlapping hours:
closes match exactly, and volume and trade counts match on every hour except
the 1m archive's own truncated first hour (2026-06-11 00:00, which holds 2
minutes), where the 1h candle is the complete one.

The collector's `--backfill-days` used to default to 3.4, which silently capped
every cold start at 3.4 days whatever the interval - that default is why the
gap existed. It now defaults to the full window for the interval.

## Repository size

The tick files are gzipped, so git cannot delta-compress them: every run that
rewrites a day's file stores a fresh full blob. That grew this repo to ~2.2 GB
by 2026-08-15 at roughly **107 MB/day**. GitHub's soft limit is 1 GB (already
passed) and the hard limit is 5 GB, which at that rate arrives around
2026-09-10.

`archive_ticks.py` offloads the tick archive to a local folder when the limit
nears:

```bash
python archive_ticks.py --status                # headroom against the limits
python archive_ticks.py --archive               # copy + verify to the local folder
python archive_ticks.py --prune-older-than 14   # untrack what is safely archived
```

Verification is sha256 plus a full decompress-and-parse of the archived copy,
and `--prune` refuses to untrack any file it has not verified, so nothing is
dropped from git until a readable local copy exists.

Note that `--prune` stops the repo growing but does **not** reclaim space:
deleting a file in a new commit leaves its blob in history, and history is what
GitHub measures. Reclaiming the already-committed gigabytes needs a rewrite:

```bash
git filter-repo --path data/ticks --invert-paths
git push --force origin main
```

That rewrites every commit SHA and breaks existing clones, so only run it once
`--archive` reports every file verified.

## Granularity: what "most granular" means here

1-minute OHLCV is the finest resolution available without a paid market-data
subscription. True **tick-level data** (every individual trade and quote)
requires a paid feed — e.g. Polygon.io, Databento, Alpaca, or IEX Cloud. If
you later get an API key for one of those, `collect.py` is the single place to
plug it in; the per-day-file layout works the same for tick data.

## Dropbox mirror

[`dropbox_sync.py`](dropbox_sync.py) mirrors the collected data to Dropbox on its own hourly schedule (`dropbox.yml`, separate from the three collectors),
so the archive also exists outside git. GitHub measures a repository by its
whole history, so a file rewritten on every poll stores a fresh blob each time;
Dropbox charges for a file once however often it is overwritten. That matters most here: the 547 MB of gzipped ticks in `data/ticks/` is exactly what git cannot delta-compress, and what puts this repository at ~3.5 GB of the 5 GB hard limit. A Dropbox copy of them is the precondition for running [`archive_ticks.py`](archive_ticks.py) safely. The first mirror run carries ~550 MB; later runs send only the CSVs that moved, because the tick files never change once written.

```bash
python dropbox_sync.py --dry-run          # what would upload
python dropbox_sync.py --src . --glob "data/**/*" --dest /SPCX_data
```

Unchanged files are skipped - Dropbox publishes a `content_hash` per file,
which the script recomputes locally (sha256 over the concatenated sha256 of
4 MiB blocks) and compares first - so a run with nothing new transfers nothing.

Authorization is a one-time step: run [`dropbox_auth.py`](dropbox_auth.py)
`--gh-secrets`, which takes an app key and secret, walks the OAuth code
exchange, and stores `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET` and
`DROPBOX_REFRESH_TOKEN` as Actions secrets. The workflow tests for those three
on each run and mirrors as soon as they exist, so there is nothing else to
switch on. Use an **App folder** app: its paths are sandboxed under
`/Apps/<AppName>/`, which both keeps it away from the rest of the Dropbox and
sidesteps a team account's unwritable root.
