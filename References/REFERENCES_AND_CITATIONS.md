# References & Citations — LienLens SKYVEX'26 Submission

## Regulatory & Legal Frameworks Referenced
- **MHA / I4C SOP (02 January 2026):** *Standard Operating Procedure (SOP) for NCRP-CFCFRMS, Custody, Restoration of Money and Grievance Redressal* (Clause 10.1 bank CDD/EDD & 90-day hold monitoring guideline; Clause 10.2 15-calendar-day IO verification guideline).
- **I4C Grievance Redressal Module (April 2026):** Referenced in prior Phase 1 validation research (`reports/01_red_team_validation_report.md` inside `LienLens_v1.5.6_complete.zip`).
- **Bharatiya Nagarik Suraksha Sanhita (BNSS), 2023:** Sections 106, 107, 497/503 (applicability is fact-specific and requires practicing advocate review).
- **Bharatiya Sakshya Adhiniyam (BSA), 2023:** Section 63 (electronic record admissibility is **not** automatically certified by software).
- **Advocates Act, 1961:** Software is positioned strictly as evidence-organization tooling, not legal practice or advice.

## Prior Thread Market Signals
- Reported NCRP complaints (`82.82 lakh`) and lien-marked funds scope (`₹13,485 Cr`) are carried forward strictly as prior thread validation notes. The exact share of frozen accounts held by innocent Layer-2/3 merchants vs. complicit mules is **not** published and is explicitly marked unmeasured.

## Verification & Build Status
- **Verified in Python:** Archive CRC integrity, SHA-256 checksums, JSON syntax, and synthetic CSV arithmetic (`₹0.00` diff on all rows).
- **NOT EXECUTED here:** `npm install`, `tsc --noEmit`, `vitest run` (62 tests across 5 files), and `vite build` (Node.js/npm are unavailable in this environment).
