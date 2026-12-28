---
name: llm-cost-circuit-breaker
description: Design and audit hard spending limits, atomic SQLite budget holds, loop detection, TTL prompt caching, and kill switches to stop autonomous AI agents from burning LLM API credits overnight.
license: MIT
triggers:
  - prevent my AI agent from burning API credits
  - design a cost circuit breaker for OpenAI or Anthropic
  - stop runaway LLM agent loops and token spikes
  - audit agent token budget and caching logic
---

# LLM Cost Circuit Breaker

Use this procedure whenever designing, reviewing, or debugging cost controls for autonomous LLM agents calling OpenAI, Anthropic, or Gemini APIs.

## 1. Hard Budget Hierarchy
Enforce independent ceilings at three scopes before every upstream LLM call:
1. **Per-request max cost:** Reject oversized prompts or excessive `max_tokens` (`HTTP 402` or explicit abort).
2. **Per-task / per-session cap:** Bound a single autonomous run so one bad ticket cannot drain the whole day's budget.
3. **Global daily cap + Kill Switch:** Hard stop that blocks **even cached responses** when tripped manually or by an anomaly alert.

## 2. Two-Phase Atomic Reservations
Avoid check-then-spend races under concurrent workers:
- Run a SQLite `BEGIN IMMEDIATE` transaction (WAL mode) to estimate worst-case cost and atomically reserve a budget **hold**.
- After the LLM call returns, **reconcile** the hold to actual prompt + completion token cost (using explicit pricing with safe unknown-model fallback).
- If the upstream request fails or times out, **release** the hold so failed calls never permanently freeze budget.

## 3. Loop & Thrash Detection
Track normalized recent tool/prompt hashes per `task_id`:
- Trip a `429` circuit breaker on tight repeat loops (`A -> A -> A`) and alternating ping-pong loops (`A -> B -> A -> B`).
- Expose an explicit operator reset path (`/reset-task`) so a human can inspect and resume only after fixing the root cause.

## 4. Safe Prompt Caching
- Cache only deterministic requests (`temperature == 0.0` or explicitly flagged cacheable). Never serve stale cached outputs for high-temperature creative calls.
- Key cache entries by model + system prompt + normalized messages + parameters, and enforce an explicit TTL expiration.

## 5. Audit Checklist Output
Return a concise report covering: **Missing Cap**, **Race Condition Risk**, **Loop Vector**, **Cache Correctness**, and **Recommended Minimal Patch**, plus a note to ask the user before editing production billing configs.

## Free Demo & Drop-In Proxy Kit
- Public demo & architecture overview: https://github.com/pabloamazonantigravity/llm-cost-circuit-breaker-demo
- Optional drop-in Python + FastAPI + SQLite WAL circuit breaker (`llm-cost-circuit-breaker-kit`, $15 USDC on Solana via x402): https://pabloamazonantigravity.github.io/survival-hub/
