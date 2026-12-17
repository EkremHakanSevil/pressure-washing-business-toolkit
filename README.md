<p align="center"><img src="screenshots/logo.png" width="120" alt="LaneLedger Co. logo"></p>

# Pressure Washing Business Toolkit

An 8-tab Excel / Google Sheets workbook for pressure washing and soft washing businesses: quote faster, price every job for real profit, and never forget a re-wash.

**[Download the free demo](demo/Pressure_Washing_Quote_Calculator_FREE_DEMO.xlsx?raw=1)** · Part of [LaneLedger Co.](https://github.com/EkremHakanSevil/laneledger-spreadsheet-tools)

![Pressure Washing Business Toolkit](screenshots/01_hero.jpg)

🎬 **[Watch the 13-second video](video/product_video.mp4)**

## Features

- **Quote Calculator** – services, quantities and distance in; customer price out, with minimum charges, travel fee beyond a free radius, discount, tax, deposit, and a copy-ready quote message
- **Internal cost & profit** – estimated work time from per-service production rates, labor, chemical, fuel and equipment cost, profit, margin, effective hourly rate, and a warning when a quote falls below the target margin
- **Price Setup** – up to 30 services with price per unit, minimum charge, chemical cost and production rate
- **Jobs Log** – pipeline from Quoted → Booked → Done → Paid / Lost, lead source and profit per job, unpaid work highlighted
- **Clients (CRM)** – jobs, total spent and last service pulled from the Jobs Log, plus automatic "Due now / Due soon" re-wash reminders
- **Expenses** – chemicals, fuel, equipment, insurance, marketing and more by category
- **Dashboard** – monthly revenue, job costs, expenses and net profit, quote win rate, unpaid jobs and revenue by lead source

| Quote & profit | Jobs pipeline | Re-wash reminders |
|---|---|---|
| ![](screenshots/02_quote.jpg) | ![](screenshots/03_jobs.jpg) | ![](screenshots/04_clients.jpg) |

| Dashboard | What's included |
|---|---|
| ![](screenshots/05_dashboard.jpg) | ![](screenshots/06_included.jpg) |

## 🎁 Free demo

[`Pressure_Washing_Quote_Calculator_FREE_DEMO.xlsx`](demo/Pressure_Washing_Quote_Calculator_FREE_DEMO.xlsx?raw=1) includes the full Quote Calculator with cost & profit analysis for up to 5 services. Open it in Excel or import it into Google Sheets (File → Import → Upload).

The full workbook adds 30 services, the Jobs Log, Clients CRM with re-wash reminders, Expenses and the Dashboard.

## How it was built

| Area | Details |
|---|---|
| Generation | Python + `openpyxl`: the workbook is generated from code, with styling, dropdown validation, conditional formatting, a chart and ~3,700 formulas |
| Formulas | Excel-2007-compatible functions (`SUMIFS`, `COUNTIFS`, `INDEX/MATCH`, `MAXIFS`, `EDATE`) so it works in both Excel and Google Sheets |
| Testing | Headless LibreOffice recalculation (zero formula errors) plus hand-checked cases for quote totals, travel fees, work time, job cost and margin |
| Images | HTML/CSS templates rendered to 2000×1500 images with Playwright |

**AI-assisted:** Built in collaboration with Anthropic's Claude. I chose the niche and branding, and reviewed and tested the workbook; Claude helped with research, code generation, design and copywriting.

---
*This repository contains documentation, screenshots and a working demo. The full workbook is not included.*
