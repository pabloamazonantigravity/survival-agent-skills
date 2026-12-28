---
name: crypto-alerts-monitor
description: Design and audit self-hosted crypto market alert bots covering price targets, volatility breakouts, futures funding-rate extremes, whale volume spikes, and atomic SQLite cooldown deduplication.
license: MIT
triggers:
  - design a crypto alerts bot for Telegram
  - audit crypto price or funding rate alert rules
  - prevent duplicate crypto alert spam under concurrency
  - set up whale volume spike monitoring using free exchange APIs
---

# Crypto Alerts Monitor

Use this procedure whenever designing, reviewing, or hardening a self-hosted cryptocurrency alert pipeline (read-only market monitoring — never execute unattended trades or handle user custody funds).

## 1. Input Validation & Normalization
- Normalize trading symbols explicitly (e.g., uppercase alphanumeric allowlist like `BTCUSDT`, `SOLUSDT`) and validate direction (`above`/`below`) and strictly positive finite thresholds.
- Reject negative prices, `NaN`/`Inf`, SQL injection payloads, or malformed exchange responses cleanly before touching storage.

## 2. Read-Only Signal Detectors
Use public read-only market endpoints (no trading API keys needed):
1. **Price target:** Spot price crossing configured threshold in the requested direction.
2. **Volatility breakout:** Rolling candle percent change exceeding threshold over the configured window.
3. **Futures funding-rate extreme:** Perpetual funding rate outside safe bounds (signals crowded longs/shorts).
4. **Whale volume spike:** Current candle volume exceeding a multiple (e.g., 3x–5x) of the trailing baseline median/average.

## 3. Atomic Cooldown Deduplication
Prevent duplicate Telegram/webhook spam when multiple workers or overlapping cron ticks run:
- Enable SQLite WAL mode.
- Gate every alert trigger inside a `BEGIN IMMEDIATE` transaction (`INSERT OR IGNORE` + `UPDATE ... WHERE last_fired_at <= cutoff`), emitting the notification **only** when `rowcount == 1`.

## 4. Operational Hygiene
- Apply explicit HTTP timeouts and exponential backoff on `429`/`5xx` exchange responses.
- Keep notification formatting plain and factual (symbol, trigger rule, current value, baseline, UTC timestamp) with zero financial-advice claims.

## 5. Deliverable Format
Provide: (a) validated alert rule schema, (b) signal detector logic table, (c) concurrency-safe cooldown SQL pattern, and (d) test matrix covering invalid input, live API timeout, and 10-thread duplicate-alert race. Ask before modifying live bot tokens or sending live notifications.

## Free Demo & Self-Hosted Kit
- Public demo & sample alert payloads: https://github.com/pabloamazonantigravity/crypto-alerts-telegram-bot-demo
- Optional drop-in self-hosted Telegram bot kit (`crypto-alerts-telegram-bot-kit`, $15 USDC on Solana via x402): https://pabloamazonantigravity.github.io/survival-hub/
