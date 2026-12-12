<p align="center"><img src="assets/animated-data-pipeline.svg" alt="Animated tradebot data-archive pipeline" width="100%"></p>

# Tradebot Data Archive

<p align="center"><strong>Versioned trade records, income events, market snapshots, and operational logs for reproducible strategy research.</strong></p>

<p align="center"><img alt="JSONL" src="https://img.shields.io/badge/data-JSONL-4DE2FF"> <img alt="Compressed" src="https://img.shields.io/badge/snapshots-GZIP-8F8CFF"> <img alt="Purpose" src="https://img.shields.io/badge/purpose-research-F7C85A"></p>

This is the data companion to the Tradebot projects. It stores structured outputs and frozen snapshots; application code lives in the primary trading repositories.

## Current dataset

- `trades.jsonl` — one structured record per closed trade: strategy, execution mode, side, leverage, entry/exit, P&L, exit reason, weekday, and session.
- `income.jsonl` — exchange-derived realized P&L and fee events with transaction identifiers.
- `trade_history.csv` — current compact trade log.
- `recorder_data/*.gz` — compressed open-interest and liquidation snapshots.
- `activity.log.gz` and `bot.log.gz` — compressed operational journals.

## Frozen history

`archive_pre_reset/` is an immutable snapshot of the run before the 2026-08-17 reset. It contains 174 trades with strategy detail, approximately 45 days of income events, open-interest history, and logs.

## Update flow

The archive is updated manually from the Auto Bot dashboard through its **Push all data to GitHub** action.

> [!IMPORTANT]
> This repository must contain research data only. Never commit API keys, exchange secrets, account credentials, or unredacted personal information.
