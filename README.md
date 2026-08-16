# Vivek Tradebot — data repo

**Current run (fresh from 2026-08-17):**
- `trades.jsonl` — one rich JSON record per closed trade (strategy, special/normal, side, leverage, entry/exit, pnl, exit_reason, day_of_week, session). Accumulates.
- `income.jsonl` — exchange-accurate P&L events (realized pnl + fees, with tranId), ~45d.
- `trade_history.csv` — current raw trade log (small).
- `recorder_data/*.gz` — current OI + liquidation snapshots (compressed).
- `activity.log.gz`, `bot.log.gz` — current diary/logs (compressed).

**`archive_pre_reset/`** — FROZEN full snapshot of the previous run (before the 2026-08-17 reset):
174 trades with full strategy detail, 45d income, OI history, and logs. Never modified.

Updated manually by the **"Push all data to GitHub"** button on the Auto Bot dashboard page.
