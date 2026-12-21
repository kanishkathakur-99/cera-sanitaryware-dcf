# CERA Sanitaryware: DCF Valuation & Investment Thesis

**Three-statement model · 10-year DCF · Sensitivity analysis · Sep 2026**

[![Excel model](https://img.shields.io/badge/Model-Excel-217346?logo=microsoftexcel&logoColor=white)](model/CERA_DCF_Model.xlsx)
[![Thesis](https://img.shields.io/badge/Report-PDF-B30B00?logo=adobeacrobatreader&logoColor=white)](report/CERA_Investment_Thesis.pdf)
![Sector](https://img.shields.io/badge/Sector-Building%20Materials%20%7C%20Bathroom%20Solutions-555)

---

## TL;DR

| Call | DCF equity value | Market cap | Implied upside |
|---|---:|---:|---:|
| **HOLD / WAIT** | **₹6,984 Cr** | ₹6,950 Cr | **+0.5%** |

CERA is a fundamentally strong, debt-light bathroom-solutions company with several growth levers (housing completions, faucetware, premiumisation, price hikes). But the base-case DCF value sits right on the current market cap, so there is **no margin of safety** at today's price. Wait for a better entry or for earnings-led evidence of volume and margin recovery.

![Investment thesis, page 1](images/thesis-page-1.png)

---

## How the model is built

**1. Revenue built bottom-up by segment** (`Financials` → Assumptions / Value Drivers)

| Segment | FY26 share | Driver logic |
|---|---:|---|
| Sanitaryware | 48% | Installed capacity × utilisation → in-house production × sell-through → units sold × realisation per unit, plus outsourced revenue growth |
| Faucetware | 41% | Same capacity → utilisation → volume × ASP build, plus outsourced revenue (fastest-growing segment, ~14% YoY in FY26) |
| Tiles | 10% | Growth-rate driven (outsourced) |
| Wellness | 1% | Growth-rate driven |

**2. Three linked statements, FY23A–FY30E**
- **P&L:** COGS, employee and other costs as % of revenue; D&A, other income and finance costs as % of revenue; tax as % of PBT
- **Balance sheet:** receivable, inventory and payable days drive working capital; capex rolls PP&E; retained earnings roll equity; cash is the plug from the cash-flow statement. The balance sheet check ties out to zero
- **Cash flow:** CFO, capex, investing and dividends (40% payout)

**3. DCF** (`DCF` sheet)
- Explicit forecast FY27E–FY30E from the three-statement model, extended to FY36E with EBIT growth of 12% (FY31–33) and 10% (FY34–36)
- **Cost of equity / WACC:** Rf 6.95%, market return 11.5%, beta 0.75 → **10.4%** (CERA is effectively debt-free, so WACC = cost of equity)
- **Terminal growth:** 4.0% (Gordon growth on final-year FCF)

| Bridge | ₹ Cr |
|---|---:|
| PV of forecast FCF (FY27–FY36) | 2,145 |
| PV of terminal value | 3,991 |
| **Enterprise value** | **6,136** |
| + Cash, bank balances & current investments | 849 |
| − Borrowings | (1) |
| **Equity value** | **6,984** |

**4. Sensitivity:** equity value across WACC (10–14%) × terminal growth (3–5%), built as an Excel data table.

## Key forecasts

| ₹ Cr | FY26A | FY27E | FY28E | FY29E | FY30E | CAGR FY26–30 |
|---|---:|---:|---:|---:|---:|---:|
| Revenue | 2,050 | 2,274 | 2,524 | 2,768 | 3,000 | 10.0% |
| EBITDA | 270 | 318 | 384 | 437 | 495 | 16.4% |
| EBITDA margin | 13.2% | 14.0% | 15.2% | 15.8% | 16.5% | |
| PAT | 213 | 261 | 313 | 361 | 401 | 17.2% |

## Investment view

- **Positives:** housing completion cycle, faucetware momentum (capacity to 4–5 lakh units/month by Q4 FY27), premium products at ~44% of sales, FY27 EBITDA margin guided at 13.5–14%, asset-light hybrid sourcing, debt-free balance sheet.
- **Risks:** brass, gas and power cost inflation; competition; housing and project-demand cyclicality; capacity constraints.
- **Valuation:** P/E has de-rated from ~50–65x peaks to ~34–35x, below the ~39x historical median, but EPS has also moderated, so the market is not yet rewarding the stock. Re-rating needs stronger earnings delivery.

![Investment thesis, page 2](images/thesis-page-2.png)

## Files

| File | What it is |
|---|---|
| [`model/CERA_DCF_Model.xlsx`](model/CERA_DCF_Model.xlsx) | Full model: Overview, Financials (P&L, cash flow, balance sheet, value drivers), DCF with sensitivity, Graphs |
| [`report/CERA_Investment_Thesis.pdf`](report/CERA_Investment_Thesis.pdf) | Two-page investment thesis |

**Colour code in the model:** blue = hard-coded input, black = formula, green = link to another sheet; shaded columns are forecasts.

**Sources:** CERA annual reports, earnings-call commentary and investor presentations; analyst estimates where noted in the model's Source column.

---

**Kanishka Thakur** · PGP Finance, Jio Institute · CFA Level 1 Candidate
