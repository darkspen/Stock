# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Korean stock market data pipeline that scrapes KRX-listed company prices from Naver Finance and stores them in MariaDB. There are no tests, no package manager config, and no virtual environment setup — just three Python scripts and a CSV.

## Dependencies

Install required packages manually:

```bash
pip install pandas pymysql beautifulsoup4 lxml
```

## Running the Data Updater

```bash
python DBUpdater.py
```

This immediately fetches all stock prices, then reschedules itself to run daily at 17:00. On first run it creates `config.json` with `{"pages_to_fetch": 1}`. Edit that file to increase pages (each page ≈ 10 trading days; default runtime uses 50 pages for historical depth).

## Database

MariaDB (MySQL-compatible) with hardcoded credentials in every file:

- host: `localhost`, user: `root`, password: `wjdguswns`, db: `jun`

Two tables are auto-created by `DBUpdater.__init__`:
- `company_info (code PK, company, last_update)` — KRX listing
- `daily_price (code+date PK, open, high, low, close, diff, volume)` — OHLCV data

## Architecture

```
data.csv  ──►  DBUpdater.py  ──►  MariaDB
                                    │
                               Analyzer.py (MarketDB class)
```

**`DBUpdater.py`** — write path. Reads the KRX company list from `data.csv` (path is hardcoded to `/Users/jun/Python/Investar/data.csv` — must be updated for other environments), upserts into `company_info`, then scrapes Naver Finance pagination for each stock and bulk-upserts into `daily_price` via `REPLACE INTO`.

**`Analyzer.py`** — read path. Contains the canonical `MarketDB` class used for analysis. Accepts either a 6-digit stock code (`'005930'`) or a Korean company name (`'삼성전자'`) in `get_daily_price()`. Dates default to the past year if omitted and accept any delimiter (e.g. `'2020.01.01'`, `'2020-01-01'`).

**`MarketDB.py`** — an older, simpler version of the same `MarketDB` class with camelCase method names (`getCompanyInfo`, `getDailyPrice`). `Analyzer.py`'s version is the current one and should be preferred.

## Known Issues to Be Aware Of

- `read_naver` in `DBUpdater.py` uses `df.append()` which is removed in pandas ≥ 2.0; replace with `pd.concat`.
- The CSV path in `DBUpdater.read_krx_code()` is an absolute Mac path — update it to `'data.csv'` (relative) or an appropriate absolute path for the current machine.
- All DB credentials are plaintext in source; no `.env` or config abstraction exists.
