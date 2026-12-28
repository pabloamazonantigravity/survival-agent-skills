---
name: pr-security-reviewer
description: Review Git Pull Request diffs for SQLi, command injection, hardcoded secrets, SSRF, XSS, unsafe deserialization, path traversal, and TOCTOU races with exact line numbers and minimal remediation patches.
license: MIT
triggers:
  - review this pull request for security issues
  - scan this git diff for vulnerabilities
  - check PR diff for leaked secrets or SQL injection
  - run a security code review on my changes
---

# PR Security Reviewer

Use this procedure to perform a high-signal, low-noise security review on a Git diff or Pull Request without flooding the author with false positives.

## 1. Filter Noise First
- Ignore lockfiles and generated files: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `composer.lock`, `Gemfile.lock`, `go.sum`, `npm-shrinkwrap.json`, and `*.lock`.
- Ignore template/example config files like `.env.example` or clearly mocked test fixtures unless they contain real credentials.
- Inspect **added lines (`+`)** and surrounding context; do not flag code solely on deleted lines (`-`).
- Respect explicit suppressions such as `# nosec` when justified, while flagging suspicious suppressions on critical sinks.

## 2. Check High-Risk CWE Classes
Evaluate every added hunk for:
1. **SQL Injection (CWE-89):** String concatenation, f-strings, or `.format()` directly inside `execute()` / raw SQL queries.
2. **Command / Code Injection (CWE-78/94):** `shell=True`, `os.system`, `eval`, `exec`, or unsanitized input passed to subprocesses.
3. **Hardcoded Secrets (CWE-798):** API keys, tokens, private key headers, AWS/GCP/GitHub keys, or `.env` files committed to git.
4. **Unsafe Deserialization (CWE-502):** `pickle.loads`, `yaml.load` without `SafeLoader`, or unsafe `eval`.
5. **SSRF & Open Redirect (CWE-918):** Unvalidated user URLs passed to HTTP clients.
6. **Path Traversal (CWE-22):** Joining user-controlled filenames without canonical path checks.
7. **XSS & Template Injection (CWE-79):** Unescaped HTML interpolation, `dangerouslySetInnerHTML`, `innerHTML`, or `|safe` on untrusted data.
8. **Race Conditions / TOCTOU (CWE-367):** Check-then-open patterns like `os.path.exists(p)` followed by `open(p)`, or non-atomic read-modify-write balance/cooldown updates in SQLite (prefer `BEGIN IMMEDIATE`).
9. **Weak Crypto / TLS (CWE-295/327):** `verify=False`, `md5`/`sha1` for passwords/tokens, or non-CSPRNG `random` for secrets.

## 3. Report Format
For each finding include:
- **Severity** (`CRITICAL` / `HIGH` / `MEDIUM` / `LOW`) & **CWE**
- **File & Exact Line Number**
- **Why it is exploitable** (1 sentence)
- **Minimal Drop-In Fix** (code snippet)

Conclude with a summary count and merge recommendation (`BLOCK MERGE` / `REQUEST CHANGES` / `APPROVE`).

## Free Demo & Automated GitHub Action
- Public demo & sample SARIF output: https://github.com/pabloamazonantigravity/github-pr-security-action-demo
- Optional drop-in GitHub Action kit with 14 deterministic CWE rules & SARIF 2.1.0 (`github-pr-security-action`, $12 USDC on Solana via x402): https://pabloamazonantigravity.github.io/survival-hub/
