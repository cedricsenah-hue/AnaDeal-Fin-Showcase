<p align="center">
  <img src="assets/banner.jpg" alt="AnaDeal, analysis and valuation: from financial statements to an analyst-grade valuation note" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development%20(V0.3)-C9A227?style=flat-square" alt="Status: in development, V0.3">
  <img src="https://img.shields.io/badge/Python-3.13-0B1422?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-web%20app-0B1422?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/tests-186%20automated-0B1422?style=flat-square" alt="186 automated tests">
  <img src="https://img.shields.io/badge/processing-100%25%20local-0B1422?style=flat-square" alt="100% local processing">
  <img src="https://img.shields.io/badge/source-private-5B6B80?style=flat-square" alt="Source code: private">
</p>

# AnaDeal

**AnaDeal is a financial analysis and valuation application. It reads a company's financial statements, checks them, analyses them, benchmarks them against the company's sector and the market, values the company, and writes the result up as a professional Excel model, a PowerPoint deck and an A4 analysis note.**

It is a professional project I am building on my own, **Cédric Senah**. The idea comes from my experience in financial analysis: the first hours of every file go into retyping statements, rebuilding the same tables and checking totals, before any real thinking starts. AnaDeal automates that part and keeps the analyst in charge of the judgement.

> **Who it is for.** First, **finance students and young graduates** who want to learn and practise financial analysis and valuation on real‑format statements: every step is visible, every figure stays a live formula in Excel, and the written commentary explains the reasoning. Then, one day, **professionals**: credit and leasing analysts, transaction services, corporate finance, accountants and investors.

---

## Contents
[What it does](#what-it-does) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Principles](#design-principles) · [Tech stack](#tech-stack) · [Status](#current-status) · [Roadmap](#roadmap) · [About me](#about-me) · [Contact](#contact)

---

## What it does

| Step | What AnaDeal does |
|---|---|
| **Read** | Reads French tax returns, the most standardised financial statements available for French SMEs (forms 2050 to 2053 and the simplified 2033 forms), native or scanned, for the current and the previous year. Annual reports in free format are next on the roadmap. |
| **Check** | Ties every amount to its source line, then checks subtotals, assets = liabilities and net income before any calculation. An amount that could not be read stays *n.d.*, never a silent zero. |
| **Analyse** | P&L breakdown with EBE and EBITDA kept distinct, functional balance sheet, working capital (DSO, DIO, DPO, cash conversion cycle), net debt and adjusted net debt, cash flow bridge, quality of earnings, ratios. |
| **Benchmark** | Places the company within its sector quartiles (Banque de France data by NAF code), uses sector betas and market data (ECB rates, Damodaran risk premium), every input dated and sourced. Pulls the company's public identity card (address, legal form, directors, filed accounts) from the official French registry. |
| **Value** | EBITDA multiples, five‑year DCF with a sensitivity table, book value floor, and a value range for the shares. |
| **Deliver** | A formula‑driven Excel model (15 sheets), a 17‑slide PowerPoint deck and an A4 analysis note in PDF, with written commentary on every section: key messages, red flags and recommended due diligence. |

## Screenshots

> Every visual below comes from the real application, run locally on a **fictitious company** (*SAS ALPHA DEMO INDUSTRIE*: invented name, figures and identity card). No real company data is published. See [docs/demo-data-notice.md](docs/demo-data-notice.md). The interface is in French.

<table>
<tr>
<td width="38%" valign="top">

**Opening screen**

<img src="assets/opening.gif" alt="Opening animation: the AnaDeal coin spins in 3D, catches the light, then the name appears">

</td>
<td width="62%" valign="top">

**Home: drop a document, everything else is local**

<img src="assets/home.jpg" alt="Home page with the AnaDeal coin, the drop zone and the four steps">

</td>
</tr>
</table>

**Dashboard: the company at a glance**

<img src="assets/dashboard.jpg" alt="Dashboard: identity card, accounts filed with the registry, key indicators, activity, valuation range, sector position, key messages and red flags">

Identity card and filed accounts · six key indicators · activity and margins · valuation range by method · position within the sector quartiles · key messages and red flags.

**Deliverables**

<img src="assets/deliverables.jpg" alt="Deliverables: PowerPoint deck, A4 analysis note in PDF and Excel model">

Dark cover and section dividers, clear content pages, Times New Roman throughout. Each section shows its table, its chart and the analyst's reading.

## How it works

<img src="assets/workflow.jpg" alt="Pipeline: financial statements, reading and checks, financial analysis, benchmarks, valuation, deliverables">

## Design principles

- **Flag, never guess.** An unread amount is *n.d.* and every indicator that depends on it shows *n.d.* too. An empty box on the form is recorded as an empty box, which is not the same thing.
- **Everything traceable.** Each figure keeps a link to its form, line code and page; each market input keeps its source and date.
- **Live formulas, no hard numbers.** The Excel model recomputes when an input changes; parameters sit in one assumptions sheet. Its values are checked against LibreOffice in the tests.
- **Exact arithmetic.** Decimal calculations with explicit rounding, as in accounting.
- **Confidential by design.** Documents are read on the analyst's own computer (local OCR). Only public data is fetched (market rates, sector statistics, and the company's registry number when the user asks for its identity card). No financial document is ever sent to an external service or AI.
- **Commentary by rules.** The written analysis is produced by explicit, testable rules from the computed figures, so the same file always gives the same text.

## Tech stack

| Area | Tools |
|---|---|
| Language and interface | Python 3.13, Streamlit, Altair |
| Data and calculations | pandas, Decimal arithmetic, a versioned data contract between reading and analysis |
| Document reading | pdfplumber, pypdfium2, OpenCV, Tesseract (local model), Apple Vision on macOS |
| Deliverables | openpyxl (Excel with formulas), python‑pptx (PowerPoint), reportlab (PDF) |
| Public data | ECB data API, Damodaran datasets, Banque de France sector booklets, French company registry API |
| Quality | 186 automated tests: reading, checks, financial engine, deliverables, market data, interface |

The source code is kept in a private repository.

## Current status

| Component | Status |
|---|---|
| Native PDF tax returns, forms 2050 to 2053 and 2033, current and prior year | ✅ Operational |
| Scanned tax returns (local OCR) | 🟡 Operational on the files tested, still being hardened |
| Consistency checks, review and correction of amounts | ✅ Operational |
| Financial analysis: SIG, EBE and EBITDA, working capital, net debt, cash, QoE, ratios | ✅ Operational |
| Sector benchmark, sector betas, market data | ✅ Operational |
| Valuation: multiples, DCF with sensitivity, book value | ✅ Operational |
| Excel model, PowerPoint deck, PDF analysis note | ✅ Operational |
| Annual reports and free‑format statements | 🔲 Planned |

The application runs locally on macOS; it is not deployed online. It has been tested on a fictitious file and on several real tax returns, which are kept confidential.

## Roadmap

**Next**
- Fixed assets form (2054) to read real capital expenditure.
- Annual reports and annual accounts in free format, not only tax returns.
- Multi‑year trends and projections with scenarios.

**For students and young graduates**
- A guided mode that explains each indicator and each step of the valuation.
- English interface and deliverables.

**For professionals, one day**
- Online deployment with secure accounts.
- Modules for credit, leasing and transaction services.
- Consolidated and international financial statements.

## About me

**Cédric SENAH · Finance Guy**

MSc in Finance from Montpellier Business School, with experience in financial analysis and corporate financing. I build AnaDeal on my own, from the reading of the statements to the design of the deliverables, to bring together what I know of the analyst's job and what code can do for it: speed and consistency, without giving up rigour, traceability or judgement.

## Contact

- LinkedIn: [cédric-senah](https://www.linkedin.com/in/c%C3%A9dric-senah-061407206)
- Email: [cedric.senah@gmail.com](mailto:cedric.senah@gmail.com)
- GitHub: [cedricsenah-hue](https://github.com/cedricsenah-hue)

---

<sub>AnaDeal is a personal professional project in development, not a commercial product or a company. All data shown in this repository is fictitious. Tax form numbers and line codes are public references of the French tax administration; Banque de France, ECB and Damodaran data are cited as sources and are not redistributed here. No official logo is used.</sub>
