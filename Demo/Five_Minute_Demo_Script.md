# LienLens 5-Minute Live Demo Script (SKYVEX'26)

## Pre-Demo Setup
1. Extract `LienLens_v1.5.6_complete.zip` and run locally (`npm install && npm run dev`).
2. Keep `LienLens_Demo_Case.zip` extracted beside your browser.
3. Open **Case Overview** with the **How LienLens Works** notice visible.
4. State clearly that all names, banks, accounts, and UTRs are **synthetic demo data**.

## 0:00–0:40 — Opening
- **Screen:** Case Overview (Check A — Statement Math vs. Check B — Disputed Credit).
- **Dialogue:** Introduce fragmented evidence in bank lien/freeze situations and LienLens's deterministic, human-review-only framing (not legal certification or account unfreezing).

## 0:40–1:20 — Case Introduction (`LL-2026-00418`)
- **Screen:** Overview cards (`₹24,500.00` disputed credit, Delivery Proof missing, Minimum Observed Closing Balance).
- **Dialogue:** Introduce fictional merchant **Northstar Digital Supplies** (`XXXXXX4821`), `₹8,00,000.00` closing balance, disputed `₹24,500.00` credit on `2026-11-15` (`UTR631904827155`, Invoice `NDS-2026-1109`), and commingled-fund fungibility caveat.

## 1:20–2:20 — Document Ingestion
- **Action:** Open **Document Ingestion**, upload `synthetic_bank_statement.csv`, then `bank_lien_notification.pdf`.
- **Expected Output:** Safe filename, `automatedStatus`, and Web Crypto SHA-256 hash; PDFs marked for manual review only (no OCR).

## 2:20–3:20 — Financial Reconciliation
- **Action:** Open **Reconciliation**, enter `750000.00` in **Optional Opening Balance (INR)**, then click **Export Formula-Safe CSV**.
- **Expected Output:** Live recalculation showing `Origin: USER_PROVIDED` and `VERIFIED_USER_PROVIDED` (or `MISMATCH_USER_PROVIDED` if tested with a wrong value like `700000.00`).

## 3:20–4:15 — Evidence Organisation
- **Action:** Open **Procedural Tracker**, adjust **Reference Date (UTC)**, and click **Copy Complete Draft**.
- **Expected Output:** MHA SOP (02.01.2026) milestone status without false statutory breach labels; editable draft copied with non-auto-submission guardrails.

## 4:15–4:45 — Dossier Generation
- **Action:** Open **Evidence Dossier** and click **Download Safe HTML Dossier** (or **Print / Save PDF**).
- **Expected Output:** 16-section A4 print-ready HTML/PDF review dossier with epistemic tags, SHA-256 manifest, discrepancy rows, and human sign-off block.

## 4:45–5:00 — Closing
- **Dialogue:** Summarize the practical value: a defensible, deterministic evidence pack before legal fees are spent on unstructured file dumps.
