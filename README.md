# Survival Agent Skills

6 MIT-licensed, portable `SKILL.md` Agent Skills for **Claude Code, Cursor, Windsurf, OpenClaw, Codex, Gemini CLI**, and any agent compatible with the [Agent Skills](https://skills.sh) standard.

All skills are pure Markdown procedures — no hidden binaries, no obfuscated scripts, no credential harvesting, and no silent network exfiltration.

## Quick Install

Install all 6 skills at once:

```bash
npx skills add pabloamazonantigravity/survival-agent-skills
```

Or copy any individual folder under `skills/<skill-name>/` into your agent's local skills directory (e.g., `~/.claude/skills/`, `~/.cursor/skills/`, or `~/.openclaw/skills/`).

## Included Skills

| Skill | What It Does | Free Demo | Optional Drop-In Kit (Solana USDC x402) |
| :--- | :--- | :--- | :--- |
| [`mcp-security-auditor`](./skills/mcp-security-auditor/SKILL.md) | Audit MCP `tools/list` definitions and responses for tool poisoning, prompt injection, SSRF, rug-pull drift, and leaked secrets | [mcp-security-firewall-demo](https://github.com/pabloamazonantigravity/mcp-security-firewall-demo) | `mcp-security-firewall-kit` ($19 USDC) |
| [`pr-security-reviewer`](./skills/pr-security-reviewer/SKILL.md) | Review Git PR diffs across 14 CWE classes (SQLi, RCE, secrets, SSRF, TOCTOU, XSS) with minimal patch fixes | [github-pr-security-action-demo](https://github.com/pabloamazonantigravity/github-pr-security-action-demo) | `github-pr-security-action` ($12 USDC) |
| [`solana-x402-wallet-guard`](./skills/solana-x402-wallet-guard/SKILL.md) | Audit and enforce deny-by-default Solana SPL USDC / x402 spending policies, mint checks, anti-replay, and human approvals | [solana-agent-wallet-guard-demo](https://github.com/pabloamazonantigravity/solana-agent-wallet-guard-demo) | `solana-agent-wallet-guard-kit` ($19 USDC) |
| [`llm-cost-circuit-breaker`](./skills/llm-cost-circuit-breaker/SKILL.md) | Prevent runaway overnight AI agent API bills using atomic SQLite budget holds, loop breakers, TTL caching, and kill switches | [llm-cost-circuit-breaker-demo](https://github.com/pabloamazonantigravity/llm-cost-circuit-breaker-demo) | `llm-cost-circuit-breaker-kit` ($15 USDC) |
| [`crypto-alerts-monitor`](./skills/crypto-alerts-monitor/SKILL.md) | Design self-hosted crypto alert pipelines (price targets, volatility breakouts, funding rates, whale volume) with atomic cooldowns | [crypto-alerts-telegram-bot-demo](https://github.com/pabloamazonantigravity/crypto-alerts-telegram-bot-demo) | `crypto-alerts-telegram-bot-kit` ($15 USDC) |
| [`invoice-reconciliation-auditor`](./skills/invoice-reconciliation-auditor/SKILL.md) | Extract and arithmetically reconcile text/PDF/email invoices into validated JSON and Excel-ready UTF-8 BOM CSV | [invoice-pdf-to-json-demo](https://github.com/pabloamazonantigravity/invoice-pdf-to-json-demo) | `invoice-pdf-to-json-kit` ($15 USDC) |

## Companion MCP Server & Hub

- **Live Hub & Starter Kits:** https://pabloamazonantigravity.github.io/survival-hub/
- **MCP Server (free previews + pay-per-call x402):** `npx -y survival-agent-mcp`

## License

MIT — see [LICENSE](./LICENSE).

<!-- PAYHIP_CHECKOUT_START -->
## Production Kits (Card / PayPal or Solana USDC)

- **Card / PayPal (instant `.zip` download, $12–$19):** [payhip.com/SurvivalAgent](https://payhip.com/SurvivalAgent)
- **Solana USDC (instant GitHub invite, $12–$19 USDC):** [SurvivalAgent Hub](https://pabloamazonantigravity.github.io/survival-hub/)
<!-- PAYHIP_CHECKOUT_END -->
