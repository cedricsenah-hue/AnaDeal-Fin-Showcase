<p align="center">
  <img src="assets/banner.png" alt="AnaDeal Fin, from financial PDFs to verified, analysis-ready data" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-prototype%20V0.2-E0A83A?style=flat-square" alt="Status: prototype V0.2">
  <img src="https://img.shields.io/badge/Python-3.10%2B-0B1626?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-web%20app-0B1626?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/pandas-data-0B1626?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/OpenCV-table%20detection-0B1626?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Excel-formula--driven%20export-0B1626?style=flat-square" alt="Excel">
  <img src="https://img.shields.io/badge/source-private-5B6B80?style=flat-square" alt="Source code: private">
</p>

# AnaDeal Fin

**AnaDeal Fin is a personal project: a financial analysis application that turns French corporate tax returns (PDF) into verified, structured data, consistency checks, first financial indicators and a formula‑driven Excel model.**

It automates the repetitive part of financial analysis (re‑keying figures from PDFs, re‑checking totals) while keeping the analyst in control: every amount is traceable to its source, and every uncertain reading is flagged rather than guessed.

> **What works today:** extraction of native PDF tax returns (forms 2050 to 2053), Cerfa code mapping, 24 consistency checks, indicators, Excel export.
> **What is experimental:** scanned PDFs (OCR). **What is planned:** everything listed in the [roadmap](#roadmap).

---

## Contents
[Value proposition](#value-proposition) · [The business problem](#the-business-problem) · [Features](#features-developed) · [Screenshots](#screenshots) · [Example workflow](#example-analysis-workflow) · [Tech stack](#tech-stack) · [Architecture](#simplified-architecture) · [Status](#current-status) · [Roadmap](#roadmap) · [About](#about-the-developer) · [Contact](#contact)

---

## Value proposition

| For the analyst | How AnaDeal Fin helps |
|---|---|
| **Speed** | Figures from the four main tax return forms are read automatically instead of being re‑keyed by hand. |
| **Reliability** | 24 accounting consistency checks run before any calculation. A misread figure breaks a total and is caught. |
| **Traceability** | Each amount is linked to its official form code and its page, and highlighted on the original document. |
| **Control** | Uncertain readings are flagged, shown next to the PDF excerpt and can be corrected; everything recomputes instantly. |
| **Usable output** | The Excel export is fully formula‑driven: change an input and the balance sheet, P&L, checks and ratios update. |

## The business problem

In credit analysis, leasing, transaction services or corporate finance, the first hours of a file are often spent on low‑value work: retyping financial statements from PDFs into a spreadsheet, rebuilding the balance sheet and P&L, then checking that totals still add up.

In France, companies file their accounts on standardised tax forms (the *liasse fiscale*). Each line of these forms carries an official two‑character code (for example **FL** for net revenue, **DL** for total equity, **HN** for net income). AnaDeal Fin uses these codes as anchors: once an amount is attached to its code, it can be mapped, checked and analysed in a consistent way, whatever the company or the accounting software that produced the PDF.

## Features developed

**Document extraction**

- Import of financial PDF files.
- Automatic detection of forms 2050 (assets), 2051 (liabilities), 2052 and 2053 (income statement).
- Reading of native PDFs from their embedded text, with the coordinates of every word.
- Detection of table lines and construction of a **virtual cell grid**: each page becomes a spreadsheet‑like table.

**Mapping, checks and analysis**

- Each amount is attached to its Cerfa code, with safeguards (official code order, flags on doubtful readings).
- 24 consistency checks: subtotals, totals, *assets = liabilities*, *balance sheet net income = P&L net income*.
- Review screen: the analyst can verify and correct any extracted amount.
- Indicators: revenue, reported EBITDA (*EBE*), margins, net income, equity, net financial debt, leverage, working capital in days of revenue.

**Excel export**

- Workbook generated with live formulas, no hard‑coded results.
- Sheets: tax return data (editable inputs), mapping table, normalised balance sheet and P&L, checks, key indicators, and the gridded PDF pages.
- One single mapping table (Cerfa code → normalised line item) shared by the application and the workbook.

**Experimental: scanned PDFs (OCR)**

- Scanned documents are under development, first with Tesseract, then with an Apple Vision integration on macOS.
- First tests on a scanned tax return detected the forms and the table grid, but the reading of amounts and their matching to Cerfa codes are **not yet reliable**. This feature is not presented as validated.

## Screenshots

> All screenshots come from the real application running locally, on a **fictitious tax return** created for this showcase (*SAS ALPHA DEMO INDUSTRIE*, invented company and figures). No real company data is published. See [docs/demo-data-notice.md](docs/demo-data-notice.md).
> The interface is currently in French.

**1. Tax return extraction**

<img src="assets/extraction.png" alt="Extraction screen with amounts attached to Cerfa codes and highlighted on the PDF">


① Forms detected automatically in the document · ② Number of amounts flagged for review · ③ Amounts attached to their Cerfa code, editable · ④ Original page with every extracted cell highlighted (green: read and attached, orange: to review)

**2. Consistency checks**

<img src="assets/checks.png" alt="24 consistency checks, all passed on the demo file">


① Summary of the 24 checks · ② Each check written with Cerfa codes (e.g. `GG = FR-GF`) · ③ Result, with a tolerance for the rounding of each line to the euro

**3. Indicators and Excel export**

<img src="assets/dashboard.png" alt="Key financial indicators computed from the tax return">


① Reported EBITDA and margin · ② Leverage (net debt / EBITDA) · ③ Download of the formula‑driven Excel model

**4. Excel model (formula‑driven)**

<img src="assets/excel-model.png" alt="Normalised P&L sheet of the exported workbook, with its SUMIFS formula">


Normalised P&L sheet of the exported workbook. The selected cell shows the real formula: it sums the tax return lines through the shared mapping table. Values shown after recalculation.

**5. Free gridding of any PDF page**

<img src="assets/grid.png" alt="PDF page turned into a grid of cells and its spreadsheet view">


① Cells detected on the page · ② Spreadsheet view of the same page, exportable to CSV · ③ Detection method (table lines or text alignment)

## Example analysis workflow

<img src="assets/workflow.png" alt="Processing pipeline: Financial PDF, document extraction, Cerfa mapping, consistency checks, financial indicators, Excel export">

1. **Upload** the tax return PDF.
2. **Extraction**: the forms are located, each page is turned into a grid of cells.
3. **Mapping**: each amount is attached to its Cerfa code and to a normalised line item.
4. **Checks**: 24 controls verify the reading. Any doubtful amount is flagged.
5. **Review**: the analyst compares flagged amounts with the PDF excerpt and corrects them if needed.
6. **Indicators**: margins, debt, leverage and working capital are computed.
7. **Export**: the Excel model is downloaded, ready for adjustments and projections.

On the fictitious demo file: 4 forms detected, 98 amounts extracted, 24/24 checks passed, 0 amounts to review.

## Tech stack

| Area | Tools |
|---|---|
| Language and interface | Python, Streamlit |
| Data | pandas, NumPy |
| PDF reading | pdfplumber (text and coordinates), pypdfium2 (page rendering) |
| Table detection | OpenCV, Pillow |
| OCR (experimental) | Tesseract via pytesseract, Apple Vision via PyObjC on macOS |
| Deliverables | Excel workbooks generated with openpyxl |

## Simplified architecture

```text
app.py                      Streamlit interface (extraction, checks, indicators, free gridding)
engine/
├── pdf_grid.py             PDF reading, table line detection, virtual cell grid
├── cerfa.py                Form detection and attachment of amounts to Cerfa codes
├── controls.py             Consistency checks and financial indicators
└── excel_export.py         Formula-driven Excel workbook
data/
└── cerfa_mapping.csv       Single reference table: Cerfa code → label → normalised line item
```

Design choices: rules are written once (checks are expressions of Cerfa codes, reused both in Python and as Excel formulas), the mapping table is the single source of truth, and the tool **flags rather than guesses**. The source code is kept in a private repository.

## Current status

| Component | Status |
|---|---|
| Native PDF tax returns, forms 2050 to 2053 | ✅ Operational |
| Cerfa code mapping and 24 consistency checks | ✅ Operational |
| Review and correction of extracted amounts | ✅ Operational |
| Reported indicators (EBITDA, net debt, working capital) | ✅ Operational |
| Formula‑driven Excel export | ✅ Operational |
| Scanned PDFs (OCR) | 🟠 Experimental, not reliable yet |
| Adjusted EBITDA, adjusted net debt, normative working capital | 🔲 Planned (V0.3) |

Tests performed: a fictitious tax return built for this showcase (98 amounts, 24/24 checks) and a real native tax return, kept confidential (forms recognised, 94 amounts extracted, Excel workbook generated and opened on macOS). The application runs locally; it is not deployed online.

## Roadmap

**V0.2 · Current prototype**

- Extraction of French tax returns (native PDFs).
- Consistency checks.
- Excel export.
- Experimental OCR for scanned PDFs.

**V0.3 · Financial adjustments** *(planned)*

- Adjusted EBITDA (quality of earnings).
- Adjusted net debt (debt‑like items).
- Normative working capital.
- Adjustments documented and validated by the analyst.
- More forms and appendices.

**Future developments** *(not available today)*

- Import of unstructured annual accounts.
- Consolidated and international financial statements.
- Dynamic financial modelling, forecasts and scenarios.
- Company valuation.
- Dedicated modules for credit, leasing and transaction services.
- Educational dashboards for non‑specialists.
- AI assistant to support analysis and verification.

## About the developer

**Cédric SENAH · Finance Guy**

MSc in Finance (Montpellier Business School). Background in financial analysis and credit risk, with experience in corporate financing and leasing. AnaDeal Fin was born from that experience: the same manual steps repeated on every file, and the conviction that they can be automated without giving up rigour, traceability or the analyst's judgement.

The project combines business expertise (reading tax returns, accounting consistency, credit and deal analysis) with Python development, data structuring and the design of a tool built for its users.

## Contact

- LinkedIn: [cédric-senah](https://www.linkedin.com/in/c%C3%A9dric-senah-061407206)
- Email: [cedric.senah@gmail.com](mailto:cedric.senah@gmail.com)
- GitHub: [cedricsenah-hue](https://github.com/cedricsenah-hue)

---

<sub>AnaDeal Fin is a personal project in development, not a commercial product or company. All data shown in this repository is fictitious. Cerfa form numbers and line codes are public references of the French tax administration; no official logo is used.</sub>
