# Pricing Data Quality Monitor

Daily data quality checks for **end-of-day equity prices** and the **U.S. Treasury par yield curve**, with a detection test that plants known errors and measures how many the checks catch.

## The problem

Valuations, risk numbers and P&L are only as good as the prices behind them. Market data errors are common and usually quiet:

- a vendor repeats yesterday's close for days (**stale price**)
- a price is printed 10× too high for one day (**bad print**)
- a stock split isn't applied, so the price appears to halve overnight (**unadjusted split**)
- a yield of 4.5% arrives as 45 (**decimal slip**), or a tenor is simply blank
- two vendors disagree, and nobody notices until a report doesn't tie out

None of these crash a pipeline. They load fine and flow downstream. The usual defence is a handful of fixed-threshold rules, which raises two problems:

1. **Naive rules get the market wrong.** A day when every stock falls 8% is a market move, not 30 bad prices, and an inverted yield curve is real, not an error.
2. **Nobody measures the checks themselves.** A data quality check that has never been tested against known errors has an unknown catch rate. You can't say how many problems it misses or how often it raises false alarms.

## The solution at a glance

Each weekday the monitor:
- loads prices for 30 large-cap stocks
- loads the Treasury curve from two publishers (Treasury and FRED) and compares them
- runs **16 checks** (SQL and statistical) that adjust for market-wide moves and don't let one outlier distort the baseline
- writes an HTML report and a CSV of every flag

A **detection test** then plants labelled errors in a copy of the data and reports **recall, precision and false alarms per error type**. On real data it caught **129 of 130 planted errors (99.2% recall) at 97.7% precision** ([results](#results-on-real-data-run-of-november-23-2026)).

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Free public sources"]
        Y[Yahoo Finance<br/>30 stocks, OHLCV]
        T[U.S. Treasury<br/>par yield curve, 14 tenors]
        F[FRED<br/>DGS1MO–DGS30, 11 tenors]
    end

    GH[GitHub Actions<br/>weekdays 23:30 UTC] -.->|pdq daily| FETCH
    Y --> FETCH[pdq fetch<br/>fetch.py]
    T --> FETCH
    F --> FETCH
    FETCH --> DB[(SQLite<br/>prices, yields)]

    subgraph Checks["pdq check"]
        DB --> SQL[SQL checks<br/>sql/checks/*.sql]
        DB --> STAT[Statistical checks<br/>checks.py + stats.py]
        SQL --> ISS[(issues)]
        STAT --> ISS
    end

    subgraph Eval["pdq evaluate"]
        DB --> INJ[Plant labelled errors<br/>inject.py]
        INJ --> RERUN[Re-run all 16 checks]
        RERUN --> SCORE[Score: recall, precision,<br/>false alarms<br/>evaluate.py]
    end

    ISS --> OUT[reports/report.html<br/>issues.csv]
    SCORE --> OUT
```

The two commands share the same check code: `pdq check` runs it on the data as loaded, and `pdq evaluate` runs it again on a copy with errors planted, so what gets scored is exactly what runs in production.

## How it's implemented

### Data sources (all free, no account)

| Data | Primary | Comparison source |
|---|---|---|
| Equities | Yahoo Finance via `yfinance` (split-adjusted, not dividend-adjusted) | none on live data (see below) |
| Treasury curve | U.S. Treasury daily par yield curve CSV, 14 tenors 1M–30Y | FRED constant-maturity series DGS1MO–DGS30, 11 tenors |

The equity cross-source checks (`cross_source_price`, `cross_source_level_shift`) need a second price vendor. The free ones tried, Stooq and Nasdaq.com, block scripted downloads, so these two checks run only on the synthetic demo data. Adding a keyed vendor later (Tiingo, Alpha Vantage) means one loader in `fetch.py` that returns the same columns.

### The 16 checks

| Check | Data | How it works | Severity |
|---|---|---|---|
| `price_validity` | equity | SQL: missing close, any non-positive price, high < low, open/close outside the high–low range (0.01% rounding tolerance), negative volume | error |
| `duplicate_row` | equity | SQL: same symbol and date loaded twice | error |
| `stale_price` | equity | SQL gaps-and-islands with window functions: the same close on 3+ days in a row after the first | warn |
| `missing_day` | equity | SQL: no row on a date when at least 80% of symbols report, between the symbol's first and last row | error |
| `bad_print_spike` | equity | Market-adjusted log return whose robust z-score (median/MAD of the previous 60 days) is above 6 in either direction, **and** the next day reverses it | error |
| `possible_unadjusted_split` | equity | Outlier whose raw price ratio (today's close / previous close) is within 3% of 2:1, 3:1, 4:1, 5:1, 10:1 or 3:2 (either way) and does not reverse | error |
| `return_outlier` | equity | Any other outlier: may be real news, so it needs a person to look | warn |
| `cross_source_price` | equity | Day-over-day change in the ratio of the two vendors' closes above 2%, and the ratio comes back the next day (demo data only: no second live vendor) | warn |
| `cross_source_level_shift` | equity | Same, but the ratio stays: one vendor applied an adjustment the other did not (demo data only) | warn |
| `yield_out_of_range` | rates | SQL: yield outside −1% to 25% (catches 4.5 loaded as 45) | error |
| `missing_tenor` | rates | A tenor blank on a publication date, for tenors published on at least 90% of dates between their first and last value | error |
| `yield_spike` | rates | One-day move over 40 bp, or robust z-score of the daily change above 6 in either direction, reversed the next day | error |
| `yield_jump` | rates | Same, not reversed: probably a real market move | warn |
| `curve_kink` | rates | Tenor's gap from the straight line between its neighbouring tenors, compared with its median gap over the previous 60 days; over 20 bp more than usual. Interior tenors only (1M and 30Y have one neighbour) | warn |
| `cross_source_yield` | rates | SQL: Treasury vs FRED for the same tenor and date differ by more than 2 bp | warn |
| `curve_inversion_change` | rates | 10Y–2Y spread changes sign and holds for 5 days | info |

All thresholds live in `config.toml`.

### The detection test

`pdq evaluate` (or `pdq check --with-eval`):

1. Runs every check on the data as loaded. This is the **baseline**: on real data, these flags are real problems or real market events.
2. Plants errors in a copy, 10 of each type by default. It stores a label for every planted error in `evaluation_labels.csv`. The planted types:
   - equity: stale runs (4 repeated bars), dropped rows, duplicates with a 1% different close, bad prints (×10, ×0.1, ×1.25, ×0.8), unadjusted 2/3/4-for-1 splits, swapped high/low, a 5% one-day error in the comparison vendor
   - rates: 25–75 bp spikes, ×10 decimal slips, blank tenors, a 5 bp error in the FRED copy
3. Re-runs the checks and scores them:
   - **caught:** any error or warning lands on the planted (dataset, date, key)
   - **classified:** the flag came from the check meant for that error type
   - **false alarm:** a new flag (not in the baseline) that matches no planted error

## Design decisions and trade-offs

- **Robust z-scores, using past data only.** The median and MAD come from the previous 60 days, not including today. A bad value cannot widen its own yardstick, and one old spike does not blunt later ones the way it would with mean and standard deviation.
- **Market-adjusted returns.** Each stock's return minus that day's cross-sectional median. A day when everything falls 8% is a market event, not 30 data errors (there is a test for exactly this).
- **Spike-then-revert logic.** A price printed 10× too high shows up as +230% then −230% in log terms. Treating that as one bad print, and not flagging the day after, keeps the reversal from being counted as a second error.
- **Catch-up suppression.** After a stale run ends, the price jumps to where it should be. That jump is already explained by the `stale_price` flag, so it is not raised again as an outlier.
- **Ratio, not level, for vendor comparison.** Vendors adjust for dividends differently, so their levels drift apart slowly. The day-over-day change in their ratio is near zero unless something is wrong.
- **Kink attribution.** A bad 5Y value also bends the lines used to test 3Y and 7Y. The check reports only the tenor with the largest excess, and does not blame an interior tenor when its end-tenor neighbour (1M or 30Y) has its own jump.
- **Inversions are not errors.** A negative 2s10s spread is real (it stayed negative from mid-2022 to late 2024). It is reported as info when it changes sign, never as a data problem.

- **Measure the checks, don't just write them.** Planting labelled errors turns "we have checks" into "we catch 99% of these error types with 3 false alarms". It also exposes the weak spots: see the one missed yield spike below.

## Results

### Results on real data (run of November 23, 2026)

Data checked: 29,310 Yahoo price rows for 30 stocks, 13,122 Treasury and 10,692 FRED yield rows, January 2023 to November 2026.

| Measure | Result |
|---|---|
| Planted errors caught (recall) | **129 of 130 (99.2%)** |
| Precision (new flags that were planted errors) | **97.7%** |
| False alarms | 3 |

| Dataset | Error type | Planted | Caught | Recall |
|---|---|---|---|---|
| equity | bad print | 10 | 10 | 100% |
| equity | duplicate row | 10 | 10 | 100% |
| equity | invalid OHLC (high/low swapped) | 10 | 10 | 100% |
| equity | missing day | 10 | 10 | 100% |
| equity | stale run (4 days each) | 40 | 40 | 100% |
| equity | unadjusted split | 10 | 10 | 100% |
| rates | Treasury vs FRED mismatch | 10 | 10 | 100% |
| rates | decimal slip | 10 | 10 | 100% |
| rates | missing tenor | 10 | 10 | 100% |
| rates | yield spike | 10 | 9 | 90% |

Every caught error was also flagged by the check meant for its type. The one miss was a yield spike, most likely on one of the bill tenors FRED doesn't publish (1.5M, 2M or 4M), so the Treasury-vs-FRED check could not see it, and the move stayed under the 40 bp jump limit, the robust z-score limit and the kink limit. The equity cross-source error type is not planted on real data because there is no second live stock vendor.

On the synthetic demo data (`pdq demo`) the checks catch 140/140 planted errors with about 98% precision. Synthetic errors are easier to spot than real ones, so the real-data numbers above are the ones to quote.

## Running it

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e ".[live,dev]"

pdq demo                 # synthetic data, no internet needed: reports/demo/report.html
pytest -q                # 16 tests

pdq fetch                # real data from 2023-01-01 (change in config.toml)
pdq check --with-eval    # checks + detection test on the real data: reports/report.html
```

`pdq daily` runs fetch and check together. The GitHub Action in `.github/workflows/daily.yml` runs the tests, then `pdq daily --with-eval` every weekday at 23:30 UTC (after the US close and the Treasury curve are out), and uploads the report as a build artifact.

## Tech stack

Python · SQLite (window functions, gaps-and-islands SQL) · pandas · NumPy · matplotlib · yfinance · pytest · GitHub Actions

## Project layout

```
config.toml              thresholds and ticker list
sql/schema.sql           SQLite tables: prices, yields, issues
sql/checks/*.sql         the SQL checks (window functions, gaps-and-islands, cross joins)
src/pdq/fetch.py         Treasury, FRED and Yahoo loaders
src/pdq/checks.py        statistical checks + the runner that calls the SQL ones
src/pdq/stats.py         robust z-score, spike-then-revert helper
src/pdq/inject.py        error planting with labels
src/pdq/evaluate.py      recall / precision / false alarms
src/pdq/report.py        HTML report with charts
src/pdq/sample.py        synthetic data (Nelson-Siegel curve, fat-tailed returns)
tests/                   pytest suite
```

## Ideas for next steps

- Add more asset classes:
  - corporate bond prices
  - futures settlements
  - the daily FX rates that FRED publishes
- Add a reference-data check: ticker changes and delistings against an exchange symbol list.
- Track flag counts over time and alert when a day's count breaks from its own history (monitoring the monitor).
