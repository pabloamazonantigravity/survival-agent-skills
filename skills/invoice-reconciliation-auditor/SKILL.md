---
name: invoice-reconciliation-auditor
description: Extract and arithmetically reconcile invoices from plain text, PDFs, or emails into validated JSON and Excel-ready UTF-8 BOM CSV, handling US and EU/LatAm decimals and Spanish/English tax headers.
license: MIT
triggers:
  - extract invoice data to JSON or CSV
  - reconcile line items and taxes on this invoice
  - parse EU or Spanish invoices with Base Imponible and IVA
  - validate invoice PDF totals before accounting import
---

# Invoice Reconciliation Auditor

Use this procedure whenever extracting, normalizing, or auditing invoices from text, `.eml` emails, or PDF files before handing data to accounting or spreadsheet workflows.

## 1. Locale & Decimal Normalization
Normalize numbers carefully without guessing blindly:
- **US / UK style:** `1,234.56` -> `1234.56` (comma = thousands, dot = decimal).
- **EU / LatAm style:** `1.234,56` or `100,00` -> `1234.56` / `100.00` (dot = thousands, comma = decimal).
- Preserve explicit currency codes (`USD`, `EUR`, `GBP`, `USDC`, etc.) and ISO dates (`YYYY-MM-DD`).

## 2. Filter Summary & Header Lines (Avoid Double-Counting)
Never count metadata or summary rows as billable line items. Skip rows matching common English and Spanish headers/totals:
- `subtotal`, `sub-total`, `base imponible`, `impuesto`, `iva`, `igv`, `vat`, `tax`
- `total`, `total a pagar`, `importe total`, `grand total`, `amount due`, `balance due`
- `vendor`, `supplier`, `proveedor`, `customer`, `cliente`, `invoice`, `factura`, `date`, `fecha`

## 3. Arithmetic Reconciliation Check
Always verify the math using fixed-precision decimals (`Decimal`, not binary float):
- `items_sum = sum(line.total for line in line_items)`
- Compare `items_sum` vs `subtotal` (if present), and `subtotal + tax - discount` vs `grand_total`.
- Flag `reconciled: true` only when every discrepancy is within strict rounding tolerance (typically `<= 0.01`); otherwise report `reconciled: false` with the exact `delta` and suspected missing/duplicated row.

## 4. Safe Export Format
- **JSON:** Strict schema with `vendor`, `invoice_number`, `date`, `currency`, `line_items`, `subtotal`, `tax`, `total`, `reconciled`, and `warnings`.
- **CSV:** RFC 4180 quoting with UTF-8 BOM (`\ufeff`) so Excel opens accented characters (`IVA`, `Factura`, `€`) cleanly.
- Reject corrupt PDFs, oversized unexpected binaries, or non-invoice attachments (e.g., `.png` logos) explicitly rather than emitting fabricated rows.

## 5. Output Format
Return the validated JSON summary, reconciliation status (`RECONCILED` or `MISMATCH` with exact delta), and any warnings. Ask the user before overwriting existing accounting files.

## Free Demo & Drop-In Extractor Kit
- Public demo & CLI/API examples: https://github.com/pabloamazonantigravity/invoice-pdf-to-json-demo
- Optional drop-in Python + FastAPI kit (`invoice-pdf-to-json-kit`, $15 USDC on Solana via x402): https://pabloamazonantigravity.github.io/survival-hub/
