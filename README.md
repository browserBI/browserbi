# BrowserBI

Privacy-first, zero-backend browser utilities for financial auditing, ledger preparation, and sensitive data cleanup. Everything runs locally inside your browser using WebAssembly—your files stay in local memory and are never uploaded to a server.

**Live App:** [https://browserbi.com/](https://browserbi.com/)

> **Note on this repository:** This repository hosts public documentation, sample test datasets, and the issue/feedback tracker for BrowserBI. Application source code is not published here.

## Included Tools

| Tool | What It Does | Link |
| :--- | :--- | :--- |
| **Reconciliation Engine** | Match ERP sales logs against bank or gateway payouts (PDF, CSV, Excel) in memory. Spot missing rows, amount gaps, and date differences. | [Open tool](https://browserbi.com/reconciliation-engine/) |
| **Bank Ledger Converter** | Convert bank CSV or PDF statements into a general ledger format with debits, credits, and running balances directly in your browser. | [Open tool](https://browserbi.com/bank-ledger-converter/) |
| **Data Masker (PII Redaction)** | Find and redact emails, cards, tax IDs, and IBANs in text, JSON, PDF, or Excel locally before sharing with vendors or LLMs. | [Open tool](https://browserbi.com/data-masker/) |
| **Invoice Reader (PDF & Image OCR)** | Extract invoice line items and totals from PDFs or images on your device and export clean CSV for ERP import. | [Open tool](https://browserbi.com/invoice-ocr/) |
| **JSON to Spreadsheet** | Flatten nested JSON payloads into clean CSV exports for Excel, Google Sheets, or data pipelines. | [Open tool](https://browserbi.com/json-to-human/) |
| **JWT Decoder** | Decode JWT headers and payloads locally for API debugging without sending tokens to a third-party server. | [Open tool](https://browserbi.com/jwt-decoder/) |

## How It Works

1. **Open a tool** in any modern desktop or mobile browser.
2. **Load your local file** (CSV, Excel, PDF, JSON, or image).
3. **Process in browser RAM** via client-side WebAssembly—no backend API calls carrying your file contents.
4. **Export the result** directly from your browser as CSV or masked text.

You can verify zero-upload behaviour anytime by opening **DevTools → Network** before dropping a file.

## Feedback & Bank Format Requests

Found a parsing edge case, an unsupported bank statement PDF layout, or a column mapping bug?

Please open an issue in this repository with:
- The tool name (e.g., Bank Ledger Converter, Reconciliation Engine)
- A **sanitized/fake sample layout** (never attach real bank statements or PII)
- Expected vs. actual output

## Disclaimer

BrowserBI processes data strictly on your device as an operational helper. Always review reconciled or exported figures before posting entries into your accounting or ERP system.
