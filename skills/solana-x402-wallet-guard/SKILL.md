---
name: solana-x402-wallet-guard
description: Audit and enforce deny-by-default security policies for autonomous AI agent Solana SPL USDC and x402 payments, preventing wallet drain from prompt injection, fake mints, spoofed domains, NaN amounts, or replay attacks.
license: MIT
triggers:
  - review my Solana x402 agent payment policy
  - secure an AI agent wallet on Solana USDC
  - check if this x402 payment request is safe to approve
  - design spending limits for an autonomous crypto agent
---

# Solana x402 Wallet Guard

Use this procedure whenever reviewing, designing, or gating an autonomous AI agent's Solana SPL USDC / x402 payment flow. Always ask the user before approving or modifying live wallet rules.

## 1. Deny-by-Default Core Rules
Always reject (`DENY`) a payment request unless **all** of the following pass:
1. **Finite Positive Amount:** Check `math.isfinite(amount) and amount > 0`. Explicitly reject `NaN`, `Inf`, `-Inf`, `0`, or negative numbers.
2. **Official Network & Mint:** Confirm mainnet network and the official Solana SPL USDC mint (`EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`). Reject devnet/testnet/EVM mismatches or lookalike mints.
3. **Valid Base58 Recipient:** Verify the destination is a valid Solana Base58 public key and present on the recipient allowlist (when allowlisting is active).
4. **Domain Allowlist (No Empty Bypass):** When `allowed_domains` is configured and unlisted domains are disallowed, reject empty/missing URLs and verify exact host or legitimate subdomain match (preventing spoofing like `trusted.com.evil.net`).
5. **Velocity & Spending Caps:** Enforce `max_per_tx`, `max_per_hour`, `max_per_day`, minimum cooldown between payments, and a full-balance drain guard (never spend the wallet's entire balance on one request).

## 2. Transaction Instruction Firewall
- Permit **only** SPL `Transfer` / `TransferChecked` (plus safe compute budget / memo if explicitly needed).
- Block `Approve`, `SetAuthority`, `CloseAccount`, unknown program invocations, or mixed-case spoofed instruction names.

## 3. Anti-Replay & Atomic Approvals
- Require a unique idempotency key / nonce per x402 invoice and store spent keys atomically in SQLite using `BEGIN IMMEDIATE` transactions.
- Any payment above the human-review threshold must enter a `PENDING` approval queue where operator approval transitions state atomically (`WHERE req_id = ? AND status = 'PENDING'`, verifying `rowcount == 1`) so concurrent clicks cannot double-approve.

## 4. Decision Output
Return one of:
- `ALLOW` — all policy checks passed (include remaining hourly/daily budget).
- `REQUIRE_HUMAN_APPROVAL` — policy passed except amount/risk exceeds autonomous threshold.
- `DENY` — list every violated rule and the exact reason.

## Free Demo & Drop-In Policy Engine
- Public demo & threat model: https://github.com/pabloamazonantigravity/solana-agent-wallet-guard-demo
- Optional drop-in Python + SQLite WAL policy engine (`solana-agent-wallet-guard-kit`, $19 USDC on Solana via x402): https://pabloamazonantigravity.github.io/survival-hub/
