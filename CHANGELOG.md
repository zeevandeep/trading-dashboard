# Changelog

All notable changes to JD Quant are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Fix min-qty=1 bug for expensive stocks in Ascent rebalance (2026-12-09)

#### Fixed
- **`scripts/monthly_live_rebalance.py`** — Removed `max(1, ...)` from target quantity calculation. Previously forced a minimum of 1 share per target stock, causing stocks like BOSCHLTD (₹56,715) to be bought at 5× the intended position size. Now uses `int(per_stock / price)` — if a stock costs more than the per-position budget, it is skipped.

### Fix Telegram 400: log error body + plain text fallback (2026-12-09)

#### Fixed
- **`scripts/telegram_summary.py`** — Catch `HTTPError` on Telegram send, log the response body for diagnosis, and retry without `parse_mode` as a fallback. Stops the daily mark job from failing every night due to a Markdown formatting issue.

### Fix special tick size for SOLARINDS and high-priced stocks (2026-12-02)

#### Changed
- **`src/trading/execution/kite.py`** — `_nse_tick_size()` now accepts an optional `symbol` arg. Added `_SPECIAL_TICK_SIZES` override map for stocks with exchange-mandated tick sizes not covered by price-band rules (SOLARINDS=5.0, MRF/PAGEIND/BOSCHLTD/HONAUT=1.0). Fixes "Tick size for this script is 5.00" error on SOLARINDS AMO orders.

### Dashboard: move jdquant.in from Render free tier to DO droplet (2026-11-20)

#### Added
- **`deploy/`** — self-hosting kit for the Streamlit dashboard on the DigitalOcean droplet (167.71.227.66), replacing Render's free tier (which sleeps after 15 min idle → 30–60s cold starts).
  - `setup_droplet.sh` — idempotent one-shot setup: clones repo to `/opt/jdquant`, venv + `requirements-dashboard.txt`, adds 1 GB swap, installs systemd units, and fronts Streamlit with HTTPS (reuses nginx + certbot if nginx already runs on the box, else Caddy auto-HTTPS). Opens 80/443 in ufw; port 8001 proxy rules untouched.
  - `jdquant-dashboard.service` — Streamlit on `127.0.0.1:8501`, `Restart=always`.
  - `jdquant-update.timer` / `update.sh` — every 5 min `git fetch`; on new commits hard-resets to `origin/main` and restarts (replaces Render auto-deploy, picks up GH Actions data commits).
  - `Caddyfile`, `nginx-jdquant.conf` — reverse proxy configs with websocket support.

#### Fixed
- **`deploy/setup_droplet.sh`** — switched to snap certbot. apt certbot crashed on the droplet (`OpenSSL.crypto has no attribute X509Req`) because pip-installed `cryptography`/`pyOpenSSL` in `/usr/local/lib/python3.12` shadow the apt versions. This had also silently broken renewals: the klassi.in cert expired 2026-10-24.

#### Changed
- **Port 8001 (order proxy) on 167.71.227.66** — ufw rule widened from the single IP 49.43.5.199 to the Jio range `49.43.0.0/16`. JD's home IP is dynamic (it had changed to 49.43.5.28, blocking the proxy). `PROXY_API_KEY` is still required.

### Ascent: regime-driven exit signal (2026-11-02)

#### Added
- **`scripts/monthly_live_rebalance.py`** — `--sell-all` flag: sells all current Ascent holdings without running momentum scoring. Bypasses the trend filter gate (it IS the exit from RISK_OFF). Follows the same dry-run/confirm flow as regular rebalances. RISK_OFF message now also shows `--sell-all` as the exit option.
- **`scripts/telegram_summary.py`** — Detects RISK_ON → RISK_OFF regime transitions in the daily summary. When the flip happens, prepends a 🚨 REGIME ALERT with the exact `--sell-all` command. NIFTY vs SMA value is now computed live (not read from stale stored CSV).

### Ascent: switch trend filter to 10-month SMA (Faber 2007) (2026-11-02)

#### Changed
- **`scripts/monthly_live_rebalance.py`** — Trend filter now uses 10-month SMA (average of last 10 month-end closes) instead of point-to-point comparison. RISK_ON if NIFTY today > SMA, RISK_OFF otherwise. SMA is more robust — a single outlier day 10 months ago can't distort the signal. Output now shows "price vs 10-month SMA: X%" instead of "10m return".
- **`scripts/trend_filter_paper_mark.py`** — Same SMA logic applied to `nifty_regime()`. `nifty_10m_ret` column in the paper CSV now stores % above/below SMA (positive = RISK_ON) going forward. Updated docstring to reflect Faber 2007 methodology.

### Ascent: wire NIFTY trend filter into live rebalance (2026-11-02)

#### Changed
- **`scripts/monthly_live_rebalance.py`** — NIFTY 10-month momentum regime check now runs before every rebalance. If NIFTY is below its 10-month SMA (RISK_OFF), the script exits with a clear message and places no orders — portfolio stays in cash for the month. Uses existing `fetch_benchmark()` from `trading.data.loader`. Added `--ignore-trend-filter` flag to override manually when needed. Filter was previously tracked paper-only; 105/105 days RISK_OFF since Jun 4 inception confirmed it works and the decision was made to wire it in live.

### Ascent monthly rebalance automation (2026-10-15)

#### Added
- **`.github/workflows/monthly-ascent-rebalance.yml`** — New workflow runs on the 28th of every month (7 PM IST). Computes the full momentum rebalance plan using yfinance + kite_snapshot (no Kite auth) and sends it via Telegram with exact SELLS/BUYS and the one-liner execute command. Replaces the old plain-text reminder.
- **`scripts/monthly_live_rebalance.py`** — `--no-broker` flag: uses `kite_snapshot.json` for current holdings and yfinance for prices. Enables plan computation in CI without browser Kite login. Also added `--capital auto` (default): reads latest `market_value` from `equity.csv` so capital is always correct without manual input. Helper functions: `_auto_capital()`, `_holdings_from_snapshot()`.

#### Removed
- **`.github/workflows/rebalance-reminders.yml`** — Superseded by `monthly-ascent-rebalance.yml` which sends a full signal-based plan instead of a static reminder text.

### Ascent Aug 26 duplicate orders (2026-10-15)

#### Fixed
- **`data/live/smallcap_momentum_v2_live/orders.csv`** — Aug 26 rebalance produced 2 batches (12:43 and 13:11). Confirmed batch 1 (12:43) did not execute: Sep 30 Kite snapshot quantities match exactly what batch 2 alone would produce (ADANIPOWER=64=30+34, BHEL=32=17+15, IDEA=885=479+406). Marked 17 batch 1 rows as `failed: superseded by retry batch`. Validator no longer warns about duplicate placed orders.

### Bedrock: log IEX SELL + BAJAJHLDNG BUY manual orders (2026-10-14)

#### Fixed
- **`data/live/value_quality_v1_live/orders.csv`** — Added 2 manual orders placed via AngelOne app (blocked by NSE GSM cautionary listing AB4036): SELL 13 × IEX @ Rs 107.88, BUY 1 × BAJAJHLDNG @ Rs 10,821. IEX position reduced 54 → 41; BAJAJHLDNG added as new position.
- **`data/live/value_quality_v1_live/holdings_snapshot.json`** — Updated: IEX qty 54 → 41, BAJAJHLDNG added, `cash_balance` updated Rs 13,887 → Rs 4,468 (deployed into BAJAJHLDNG, recovered from IEX sell). 15 holdings total.
- **`data/live/value_quality_v1_live/equity.csv` / `positions.csv`** — Oct 14 recomputed with correct 15-position portfolio. NAV: −1.3% | MV: Rs 66,157.

### Fix Bedrock Oct 12 rebalance data corruption (2026-10-14)

#### Fixed
- **`data/live/value_quality_v1_live/orders.csv`** — Oct 12 rebalance produced 3 batches of orders due to API retries. Batch 3 BUYs (no order_id, column-shift artefact) were superseded by Batch 5 BUYs (real order_ids, slightly different quantities). Marked 9 Batch 3 BUY rows as `failed: superseded by retry`. Also marked Batch 5 AUBANK BUY (Oct 12 day order that expired unfilled) and IOB SELL 142 (Oct 13 limit order at 30.5 that expired unfilled) as `failed: day order expired`. Filled NaN `estimated_value` on 9 placed BUY rows using AngelOne avg_price × qty.
- **`data/live/value_quality_v1_live/equity.csv`** — Oct 13 row was computed using a ghost portfolio (pre-rebalance 11 positions + AUBANK only), because the column-shift bug prevented `compute_holdings()` from detecting Oct 12 orders. Deleted and recomputed correctly from Oct 12 onwards using the new snapshot.
- **`data/live/value_quality_v1_live/positions.csv`** — Same ghost portfolio issue. Oct 12–13 rows deleted and recomputed.
- **`data/live/value_quality_v1_live/holdings_snapshot.json`** — Replaced stale Sep 27 pre-rebalance snapshot with the actual Oct 13 AngelOne holdings (14 positions: AUBANK×4, CANBK×36, CANFINHOME×5, CHOLAFIN×2, ESCORTS×1, GESHIP×2, HDFCAMC×1, IEX×54, IOB×142, LICI×11, MCX×1, MUTHOOTFIN×1, NATIONALUM×13, RECLTD×14). `epoch_start=2026-10-12` so Oct 12 (rebalance day) uses the correct portfolio. `cash_balance=Rs 13,887` (undeployed cash from failed BAJAJHLDNG buy).

#### Added
- **`scripts/daily_live_mark.py`** — Cash balance support. If `holdings_snapshot.json` has a `cash_balance` field, it is added to `market_value` in every mark. Without this, the Bedrock NAV would show −21% (positions only = Rs 52K vs invested Rs 66K) when Rs 14K of cash is sitting undeployed in AngelOne due to the BAJAJHLDNG order block. With cash, NAV is correctly ~−1.2%.
- **`scripts/validate_live_data.py`** — Relaxed `epoch_start` check: rebalance anchors (epoch_start with no matching capital event) are now `OK` instead of `WARN`, since rebalances legitimately create new snapshot anchors.

#### Pending manual action
- IEX SELL 13 — blocked by NSE GSM cautionary listing (AB4036). Must be placed manually in AngelOne app.
- BAJAJHLDNG BUY 1 — same block. Rs 10,685 of cash remains undeployed until placed manually.

### Monthly heatmap shows live returns, not paper (2026-10-14)

#### Fixed
- **`dashboard_shared.py`** `extend_returns_with_paper()` — heatmap was showing paper simulation returns for recent months (Jun +0.5%, etc.) instead of actual live NAV returns. Now accepts `live_strategy` parameter; if live equity.csv exists, uses NAV column for daily returns. Falls back to paper only if no live data.
- **`pages/1_Momentum.py`** — passes `live_strategy="smallcap_momentum_v2_live"` so Jun–Oct 2026 shows actual live performance: Jun −6.9%, Jul −0.3%, Aug +3.7%, Sep −3.8%, Oct −8.2%.
- **`pages/2_Value_Quality.py`** — same fix, passes `live_strategy="value_quality_v1_live"`.

### Live data integrity validation system (2026-10-13)

#### Added
- **`scripts/validate_live_data.py`** — Comprehensive validation script that runs after every daily mark. Catches the exact failures that caused historical data corruption:
  - `equity.csv`: NAV never resets to 1.0 after day 1, no >25% daily swings without a capital event, invested column matches capital_events sum
  - `orders.csv`: 8-column schema, no NaN timestamps in placed orders, no NaN estimated_value in placed BUYs, no duplicate placed orders same symbol/side/date
  - `capital_events.csv`: no duplicate dates
  - `positions.csv`: no cost_basis=0 for active positions
  - `kite_snapshot.json`: epoch_start ≤ snapshot date, epoch_start matches a capital event
- **`.github/workflows/daily-mark.yml`** — Added `Validate live data integrity` step with `--strict` flag (exits 1 on any error, blocking the push). Runs after every 6PM mark.

#### Fixed
- **`data/live/value_quality_v1_live/orders.csv`** — AUBANK BUY (Oct 13) had NaN estimated_value → cost_basis was 0 in positions.csv. Fixed to Rs.3,955.60 (4 × 988.9).
- **`data/live/value_quality_v1_live/positions.csv`** — AUBANK cost_basis, pnl, pnl_pct recomputed.
- **`data/live/smallcap_momentum_v2_live/orders.csv`** — 20 Aug 26 placed BUY rows had NaN estimated_value (orders placed via Kite app, value not captured). Patched to quantity × limit_price.

### Fix NAV chain-link from Jun 4 (2026-10-13)

#### Fixed
- **`data/live/smallcap_momentum_v2_live/equity.csv`** — NAV was incorrectly reset to 1.0 on Jul 8 when Rs 86,834 was added. This hid the Jun–Jul drawdown (~−9%) from the record, making the strategy look like it was break-even from Jul 8 when in reality it was already down. The NAV column has been recomputed with proper chain-linking from Jun 4: `NAV_today = NAV_prev × (mv_today / (mv_prev + cash_flow_today))`. On capital-addition days, the denominator is adjusted by the deposit so the NAV is not diluted. Result: Oct 13 NAV is now −14.9% (vs the misleading −7.1% before).
- **`data/live/smallcap_momentum_v2_live/capital_events.csv`** — Third capital event date corrected from `2026-08-26` (deposit date) to `2026-09-18` (actual deployment date, when invested jumped from Rs 96,755 to Rs 169,212). Using the deposit date would have caused a false −41% NAV spike on Aug 26.
- **`data/live/smallcap_momentum_v2_live/kite_snapshot.json`** — `epoch_start` corrected from `2026-08-26` to `2026-09-18`. The Sep 30 snapshot contains post-Sep 18 quantities (after new capital was deployed), so applying it to Aug 26 prices gave an inflated NAV. Moving epoch_start to Sep 18 ensures the snapshot is only used from the date its quantities are actually valid.

### Fix cost_basis=0 for IPCALAB/MOTHERSON/OFSS + NAV source of truth (2026-10-13)

#### Fixed
- **`data/live/smallcap_momentum_v2_live/orders.csv`** rows 120–122 — `estimated_value` was NaN for the 3 Oct 1 BUY orders (IPCALAB, MOTHERSON, OFSS) due to the column-shift bug that existed before kite.py was patched. Fixed to `quantity × limit_price`: IPCALAB 9,739 / MOTHERSON 11,154.5 / OFSS 10,458. NAV was unaffected (uses capital_events.csv, not cost_basis), but position-level P&L display showed 0% gain for all three.
- **`data/live/smallcap_momentum_v2_live/positions.csv`** — Recomputed `cost_basis`, `pnl`, and `pnl_pct` for IPCALAB, MOTHERSON, OFSS across all Oct dates where they appeared with `cost_basis=0`.

#### Added
- **`data/live/smallcap_momentum_v2_live/capital_events.csv`** — Committed to git. Three entries: Rs 9,921.55 initial (Jun 4), Rs 86,834 build-up (Jul 8), Rs 72,456.47 add-on (Aug 26). This file is the source of truth for NAV calculation in Ascent. Without it, NAV recomputation from scratch is impossible.

### Trend filter paper portfolio + automated rebalances + fundamentals refresh (2026-10-13)

#### Added
- **`scripts/trend_filter_paper_mark.py`** — Daily tracker for NIFTY 10-month momentum filter applied to Ascent. RISK-ON (NIFTY > 10m ago): copies Ascent daily return. RISK-OFF: stays flat (cash). Output: `data/paper/ascent_trend_filtered/equity.csv`. Seeded with 92 days of history: all RISK-OFF, NAV=1.0 vs Ascent 0.929 — confirming that the filter would have outperformed since Aug launch.
- **`.github/workflows/daily-mark.yml`** — Added `Trend filter paper mark` step that runs after the live mark each evening. Failures are warnings, not blockers.
- **`scripts/telegram_summary.py`** — Now includes trend filter paper NAV comparison alongside live strategies. Shows regime (RISK_ON/RISK_OFF) and NIFTY 10-month return.
- **`.github/workflows/quarterly-bedrock-rebalance.yml`** — Safe-by-default automated rebalance for Bedrock. Scheduled runs produce a dry-run preview via Telegram. Manual `workflow_dispatch` with `execute=true` triggers live execution. Never executes live without explicit opt-in.
- **`.github/workflows/rebalance-reminders.yml`** — Monthly Telegram reminder on the 28th: "Ascent Monthly Rebalance Due" so manual Kite rebalance is never forgotten.
- **`.github/workflows/refresh-fundamentals.yml`** — Quarterly fundamentals cache refresh (quarterly cron + manual trigger). Requires `SCREENER_CSRFTOKEN` + `SCREENER_SESSIONID` in GitHub Secrets. Scrapes Screener.in for all NSE 500 ex-Nifty 50 tickers (~168) and saves to parquet cache. Telegram notification on completion.

### Order fill cron improvements + Telegram summary (2026-10-13)

#### Fixed
- **`scripts/check_order_fills.py`** — `check_angel_fills()` now does a proper quantity comparison: builds expected post-rebalance holdings (snapshot + placed orders applied), fetches actual AngelOne holdings, and flags any symbol where `actual_qty != expected_qty`. Previously it only flagged BUY symbols with `actual_qty == 0`, missing partial fills and all sell verifications.
- **`scripts/check_order_fills.py`** — `check_ascent_fills()` no longer checks the pre-rebalance snapshot (which always showed new BUY positions as unfilled). Now sends a Telegram reminder listing placed orders so JD can verify manually in the Kite app — honest about the CI limitation instead of silently wrong.
- **`scripts/check_order_fills.py`** — Alert logic now distinguishes real failures (Bedrock qty mismatch → `sys.exit(1)`) from Ascent manual-check reminders (informational Telegram, no failure). Previously all "unfilled" triggered `sys.exit(1)` including the always-broken Ascent check.
- **`scripts/telegram_summary.py`** — Rewritten to show both live strategies (Ascent + Bedrock) using NAV return and market value from equity.csv. Previously showed paper portfolio stats and a stale "Rs 10K live" line.

### Post-rebalance auto-safeguards (2026-10-13)

#### Added
- **`scripts/monthly_live_rebalance.py`** + **`scripts/bedrock_live_rebalance.py`** — `_post_rebalance_cleanup()` runs automatically after every real execution (skipped on dry-run). Does three things:
  1. **orders.csv validation** — detects NaN timestamps (symptom of column-shift bug) and prints a loud warning immediately instead of failing silently days later.
  2. **Snapshot refresh** — saves current (pre-rebalance) holdings to `kite_snapshot.json` / `holdings_snapshot.json` with `date = yesterday`. This guarantees today's placed orders are always applied on top by `compute_holdings` (which uses strict `>`). Eliminates the "snapshot dated same day as rebalance → orders silently excluded" bug.
  3. **Immediate daily mark** — runs `mark_live_strategy()` right after orders log, so equity.csv reflects the new holdings without waiting for the nightly cron.
- **`scripts/kite_portfolio_sync.py`** — `fetch_and_save_snapshot()` now accepts an optional `kite=` parameter (avoids a second login when called from the rebalance script). Snapshot date also changed to yesterday consistently.

### Universe cleanup + proxy firewall + Bedrock capital + Ascent holdings fix (2026-10-13)

#### Fixed
- **`data/live/smallcap_momentum_v2_live/orders.csv`** — Repaired 66 corrupt rows from prior rebalances: orders placed via `place_orders_remote()` were written with 7 columns (missing `estimated_value`), causing a column shift that put the limit price in the `status` slot and the timestamp in `limit_price`. All rows corrected via column rotation.
- **`data/live/smallcap_momentum_v2_live/kite_snapshot.json`** — Changed `date` from `2026-10-01` to `2026-09-30` so that Oct 1 rebalance orders (ADANIPOWER SELL 64, CUB SELL 58 + 3 new entries) are applied by `compute_holdings`. Previously, the strict `>` comparison excluded same-day orders from the snapshot, leaving stale pre-rebalance holdings (ADANIPOWER, CUB) in all Oct marks.
- **`src/trading/execution/kite.py`** — `place_orders_remote()` now includes `estimated_value` in results dict (was missing, causing column-shift bug in `log_orders`). `log_orders()` now enforces a fixed 8-column schema via `reindex()` — same fix previously applied to `angel.py`.

#### Added
- **`data/live/value_quality_v1_live/capital_events.csv`** — Initial Rs 66,035.79 capital event on 2026-09-27. Required for NAV computation to correctly separate investment returns from capital additions.
- **`data/universe/nse500_starter.csv`** — Removed 8 confirmed-dead yfinance tickers (CENTURYTEX, GUJGASLTD, IBULHSGFIN, KALPATPOWR, L&TFH, MINDTREE, PEL, ZOMATO — all return "possibly delisted, no data found"). Added KPIL (Kalpataru Projects International) as replacement for KALPATPOWR. Universe: 220 → 213 tickers.

#### Infrastructure
- **Port 8001 on 167.71.227.66** — Restricted to JD's IP (49.43.5.199) only. Previously open to the world; now only accessible from known-good address. API key auth (PROXY_API_KEY) remains as second factor.
- **Ascent equity recomputed** — Oct 1–13 marks regenerated with correct 15-position post-rebalance holdings. Oct 1 NAV reset correctly shows the rebalance transition.

### BSE exchange support + daily mark price fill-forward + equity.csv guard (2026-10-13)

#### Fixed
- **`order_proxy.py`** — token_cache now stores the actual `tradingsymbol` from `searchScrip` results (not constructed as `SYM-EQ`). Fixes AB1019 "symbol/token mismatch" errors on BSE, where the trading symbol is plain `IEX` not `IEX-EQ`. Correct symbol is now used in order params for both NSE and BSE.
- **`order_proxy.py`** — `amo` flag now correctly sets `variety: "AMO"` instead of always `"NORMAL"`.
- **`scripts/daily_live_mark.py`** — Price availability check now fills forward (uses last known price) instead of skipping the whole day when one symbol has no data. If ALL symbols are missing → market holiday (silent skip). If only some symbols missing → warns and skips day. Prevents ADANIPOWER's missing data from silently blocking all subsequent marks.

#### Added
- **`.git/hooks/pre-commit`** — Guard that prevents `equity.csv` files from going backwards in a commit. Detects when the staged version's last date is older than HEAD, blocking the commit with a clear error message.

#### Investigated (no fix available)
- IEX (SELL 13) and BAJAJHLDNG (BUY 1) remain blocked by AB4036 on NSE, BSE, AMO, and browser automation (device fingerprint block CA-101). Exchange-level cautionary listing — no programmatic workaround.

### Fix double-Bearer JWT header + Oct 12 rebalance corrections complete (2026-10-13)

#### Fixed
- **`order_proxy.py`** — `_place_order_raw()` was prepending `"Bearer "` to the JWT token, but `session["data"]["jwtToken"]` already includes the `"Bearer "` prefix. This caused `"Bearer Bearer eyJ..."` → AngelOne returned `"Invalid Token"` for all direct HTTP orders. Fixed by using `auth_token` directly in the `Authorization` header (not wrapped in `f"Bearer {auth_token}"`).
- Same double-prefix bug fixed in `/api/angel/check-tradeable` stub order headers.

#### Changed
- **`scripts/retry_failed_orders.py`** — PENDING_ORDERS cleared: IOB SELL 142 and AUBANK BUY 4 are confirmed placed. IEX SELL 13 and BAJAJHLDNG BUY 1 are documented as exchange-blocked (NSE cautionary listing AB4036) — no API workaround exists.

#### Investigated
- IEX (SELL 13) and BAJAJHLDNG (BUY 1) both return AB4036: "The order cannot be processed as the token is categorised under cautionary listings by the exchange." NSE has placed both stocks on its cautionary/surveillance listing. Neither can be traded via AngelOne API.

### AngelOne idempotency fix + CSV column fix (2026-10-13)

#### Fixed
- **`order_proxy.py`** — AngelOne proxy now fetches the order book upfront before placing any orders. If an order for the same symbol/side/quantity already exists (non-rejected/cancelled), it is skipped and the existing order_id is returned. This prevents double-buying when the API returns "no response" but the order was actually placed.
- **`order_proxy.py`** — After a "no response", proxy now re-checks the order book before marking as failed. If the order landed silently, it is returned as `placed` instead of triggering a retry.
- **`src/trading/execution/angel.py`** — `log_orders()` now enforces a fixed 9-column schema via `reindex()`. Previously, orders placed via the proxy (missing `estimated_value`) wrote 8-column rows, shifting all subsequent columns and breaking CSV parsing.
- **`scripts/check_order_fills.py`** — `pd.to_datetime(..., errors="coerce")` prevents crash on malformed timestamp values in existing CSV rows.

#### Changed
- **`scripts/retry_failed_orders.py`** — updated pending orders to reflect Oct 12 rebalance corrections: SELL IOB 142 (double-buy unwind), SELL IEX 13 (failed sell), BUY AUBANK 4, BUY BAJAJHLDNG 1. Added `--dry-run` flag, order confirmation prompt, and CSV logging.

### Proxy default + secrets cleanup (2026-10-12)

#### Changed
- **`scripts/bedrock_live_rebalance.py`** — proxy is now always the default. Removed `--remote` flag; added `--local` escape hatch for the rare case of a whitelisted IP. Running without flags now correctly routes via DO proxy.
- **`scripts/retry_failed_orders.py`** — credentials now loaded from `.env` via `Secrets.from_env()` instead of hardcoded strings.

### Order fill cron + AngelOne GH secrets (2026-10-12)

#### Added
- **`scripts/check_order_fills.py`** — runs at 9:45 AM IST after any rebalance. Checks placed orders against actual broker holdings. Sends Telegram alert if any orders are unfilled. Supports both Bedrock (AngelOne live login) and Ascent (kite_snapshot.json). Exits with code 1 on failures so GH Actions marks the run as warning.
- **`.github/workflows/daily-mark.yml`** — added 4:15 UTC cron trigger (9:45 AM IST). Fill check runs on morning trigger; mark-to-market runs on evening trigger. Skips non-applicable steps via `if: github.event.schedule`.
- **GitHub secrets** — added `ANGEL_API_KEY`, `ANGEL_CLIENT_ID`, `ANGEL_PASSWORD`, `ANGEL_TOTP_SECRET` to `zeevandeep/trading-dashboard` for use in fill check and future automated rebalance.

### Bedrock Q4 rebalance partial execution (2026-10-12)

#### Infrastructure
- Fixed broken `SmartApi` local install — conflicting `SmartAPI 1.1.0` package shadowed `smartapi-python 1.5.5` on case-insensitive macOS filesystem. Removed conflict, force-reinstalled, added missing `logzero` dep.
- Fixed `SmartApi/__init__.py` import casing (`SmartAPI` → `SmartApi`).

#### Execution
- **Q4 rebalance executed via DO proxy** — 11/13 orders placed at Rs. 65,000 capital (Rs. 47K cash available after Oct 6 buy orders expired unfilled).
- **Placed:** MCX SELL, AUBANK BUY, CANBK BUY, CANFINHOME BUY, CHOLAFIN BUY, ESCORTS BUY, HDFCAMC BUY, IOB BUY, LICI BUY, NATIONALUM BUY, RECLTD BUY
- **Pending (2 orders — retry post-close):**
  - SELL 13 x IEX — "no response" near market close
  - BUY 1 x BAJAJHLDNG — "no response" near market close

### Bedrock Q3 rebalance executed + proxy overhaul (2026-10-06)

#### Fixed
- **`order_proxy.py` (AngelOne endpoint)** — rebuilt with rate-limit-safe token lookup (1s sleep per symbol, pre-fetched in batch), proper error logging, NORMAL variety (AngelOne API does not accept "AMO" variety — NORMAL orders placed after hours are queued as AMO automatically). Added `/api/angel/cancel-order` endpoint.
- **`src/trading/execution/angel.py`** — added `amo: bool = False` param to `place_orders_remote()`, passed in payload.
- **`scripts/bedrock_live_rebalance.py`** — added `--amo` flag (pass-through to proxy), correct mode label.
- **DO droplet (167.71.227.66)** — installed missing `logzero` and `websocket-client` deps for SmartApi. Switched proxy from nohup to systemd (`order-proxy.service`) for clean restarts.

#### Infrastructure
- **Bedrock Q3 rebalance executed** — 19/22 orders placed via DO proxy as AMO. 19 placed, 3 failed (IEX SELL 14, MCX SELL 1, BAJAJHLDNG BUY 1 — all blocked by AngelOne AB4036 "cautionary listing" / ASM surveillance restrictions). Net ~Rs 3,791 released.
- **3 cautionary stocks to handle manually via AngelOne app:**
  - SELL 14 IEX (reduce from 54 → 40 shares)
  - SELL 1 MCX (reduce from 2 → 1 share)
  - BUY 1 BAJAJHLDNG @ ~Rs 10,666 (new position)
- **New Bedrock target (active after fills):** AUBANK, BAJAJHLDNG, CANBK, CANFINHOME, CHOLAFIN, ESCORTS, GESHIP(2), HDFCAMC, IEX(40), IOB, LICI, MCX(1), MUTHOOTFIN(1), NATIONALUM, RECLTD

### Bedrock fundamentals infrastructure + dry-run (2026-10-05)

#### Added
- **`scripts/refresh_fundamentals_cache.py`** — scrapes Screener.in for all 168 universe tickers and saves to `data/cache/fundamentals/historical_fundamentals.parquet`. Run quarterly before rebalance. Supports auth cookies (SCREENER_CSRFTOKEN + SCREENER_SESSIONID env vars) for faster scraping. `--status` flag to inspect cache. Roadmap: swap to Screener.in Pro API when scaling.
- **`score_value_quality_from_cache()`** in `src/trading/signals/value_quality.py` — live V+Q scoring path that reads from the parquet cache + current yfinance prices instead of hitting yfinance `.info` live (which was unreliable for Indian stocks, returning only 9/168 stocks with valid fundamentals).

#### Fixed
- **`scripts/bedrock_live_rebalance.py`** — replaced `fetch_fundamentals()` (yfinance .info, broken) with `score_value_quality_from_cache()`. AngelOne `-EQ` suffix stripped from holdings before LTP lookup and order delta computation.
- **`src/trading/execution/angel.py`** — rebuilt `place_orders()` with verify-then-retry logic: on "no response", checks order book before retrying to prevent duplicate orders. Added `_get_order_book()` and `_find_in_order_book()` helpers. SmartApi import made lazy (CI-safe). SmartApi installed in `.venv`.

#### Infrastructure
- Bedrock Q4 dry-run successful: 151 tickers scored, 137 valid, top-15 identified (MUTHOOTFIN, LICI, AUBANK, CANFINHOME, IOB, ESCORTS, CANBK, BAJAJHLDNG, NATIONALUM, IEX, RECLTD, MCX, HDFCAMC, CHOLAFIN, GESHIP). 22/22 prices fetched. Awaiting execution.

### Capital events + equity fix + October rebalance (2026-10-01)

#### Added
- **`data/live/smallcap_momentum_v2_live/capital_events.csv`** — source of truth for external cash flows into each strategy. Three historical events recorded: Jun 4 initial (Rs 9,921), Jul 8 1L build-up (Rs 86,834), Aug 26 1L add-on (Rs 72,456). Total deployed: Rs 1,69,212.
- **`scripts/record_capital_event.py`** — script to record capital additions/withdrawals and recompute equity.csv from that date. Usage: `python scripts/record_capital_event.py --strategy <name> --date YYYY-MM-DD --amount <INR> --note "..." --recompute`. Supports `--list` to view all events.

#### Fixed
- **`scripts/daily_live_mark.py`** — `invested` column now sourced from `capital_events.csv` instead of cost_basis sum. Added `load_capital_events()`, `get_cumulative_invested()`, `get_capital_flow()` helpers. NAV cash flow detection now uses explicit capital events (not cost_basis delta) — fixes silent NAV distortion on rebalance days.
- **`compute_holdings()` epoch_start** — snapshot now used for all dates >= `epoch_start` (not just >= snapshot date). Fixes historical backfill using wrong orders-derived holdings after a messy rebalance. `kite_snapshot.json` updated with `epoch_start: 2026-08-26`.
- **equity.csv Aug 26 – Sep 29** — all 25 rows recomputed: `invested` now correctly shows Rs 1,69,212 (was stuck at Rs 96,756), `market_value` reflects full doubled portfolio (~Rs 1.75L), NAV chains correctly through the Aug 26 capital injection.

#### Infrastructure
- **October rebalance executed** — 14 AMO orders placed via DO proxy (167.71.227.66) at 00:39 IST. 14/14 placed, 0 failed. Exits: ADANIPOWER (64), CUB (58). New entries: IPCALAB (5), MOTHERSON (70), OFSS (1). Capital used: Rs 1,68,656.

### Kite snapshot + live mark fix (2026-09-18)
- **`scripts/kite_portfolio_sync.py`** (new) — one-time script to log into Kite, fetch actual holdings, and save `kite_snapshot.json`. Also triggers an immediate equity.csv backfill. Run this after any messy rebalance.
- **`scripts/daily_live_mark.py`** — updated `compute_holdings()` to accept `as_of_date` and `kite_snapshot` params. When a snapshot exists, uses it as ground truth and only applies orders placed after the snapshot date on top. Fixes the Aug 26 duplicate-order problem. `mark_live_strategy()` now computes holdings per-date (so backfill across rebalances works correctly).

### Bedrock live on AngelOne (pending first execution)
- Script ready: `scripts/bedrock_live_rebalance.py`
- Config: `configs/value_quality_v1_live.yaml` (top 15, Rs 1L, quarterly)
- Dry-run tested — 15 V+Q picks confirmed
- Awaiting execution during market hours

---

## [2026-07-08] — Ascent scale-up, NAV tracking, dashboard overhaul

### Added
- **Order proxy on Render** (`order_proxy.py`) — FastAPI service that forwards Kite API calls from a fixed IP. Avoids needing to whitelist travel IPs. Secured with `PROXY_API_KEY` bearer token. Deployed as `jdquant-proxy` on Render free tier. (`ebcce7a`, `49be93a`)
- **`--remote` flag** on `monthly_live_rebalance.py` — routes order placement through the Render proxy instead of calling Kite directly. (`ebcce7a`)
- **NAV-based strategy return** — time-weighted return unaffected by capital additions/withdrawals, like a mutual fund NAV. Added `nav` column to `equity.csv`, computed automatically by `daily_live_mark.py`. Dashboard shows "Strategy Return %" (NAV) alongside "P&L Rs" (absolute). (`0712555`)
- **Bedrock live rebalance script** (`scripts/bedrock_live_rebalance.py`) — quarterly V+Q rebalance on AngelOne with TOTP auto-login. Config at `configs/value_quality_v1_live.yaml`. (`70283ba`)
- **Outbound IP diagnostic** — `/api/outbound-ip` endpoint on the proxy for discovering Render's egress IP. (`49be93a`)

### Changed
- **Ascent scaled to Rs 1L / top-15** — config updated from top-5 Rs 10K to top-15 Rs 1L. July rebalance executed: 2 sells (RBLBANK, VEDL), 15 buys across momentum picks. All 17 orders filled on Kite. (`e88f923`)
- **NSE tick size logic fixed** — stocks >= Rs 5000 use 0.50 tick (was 0.10). NAVINFLUOR order had failed due to this. Fixed in `kite.py`, `angel.py`, and `order_proxy.py`. (`e2140a3`)
- **Ascent page** — replaced "Paper Trading / Simulation" section with "Live P&L" showing actual broker returns. (`24d5d6c`)
- **Rebalance page** — removed paper state comparison (Ascent is fully live now). Shows current 15 holdings directly. Removed Execute command section per user preference. Moved Live P&L to show NAV-based strategy return. (`a35822f`, `d402212`)
- **NAV reset to 1.0** on July 8 — 15-stock strategy starts with clean baseline. Old 5-stock NAV was meaningless for the new portfolio. (`20cdc67`)

### Fixed
- **Missing NAVINFLUOR order in orders.csv** — manually placed order (after tick size failure) wasn't logged. Dashboard showed 14/15 positions. (`e5687ea`)
- **Rebalance page top-5 hardcode** — was comparing live holdings against top-5 of paper state even though strategy is now top-15. Showed 10 false sell signals. (`2f94eba`)

### Infrastructure
- **Render Blueprint** (`render.yaml`) updated with second service `jdquant-proxy`
- **`requirements-dashboard.txt`** — added `fastapi`, `uvicorn`, `kiteconnect`, `httpx`
- Render proxy shared IP (`74.220.48.20`) already claimed by another Kite user — proxy built but not usable for Kite until dedicated IP is set up

### Known Issues
- Render free tier shared IPs can't be whitelisted on Kite (already claimed). Need dedicated static IP ($7/mo Render paid or Oracle Cloud free tier) for the proxy to work.
- System Python missing `SmartApi` module — must use `.venv/bin/python` for AngelOne scripts.
- NumPy 1.x/2.x compatibility warnings on every script run (cosmetic, doesn't affect execution).
