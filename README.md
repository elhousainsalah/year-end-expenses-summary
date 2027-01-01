<p align="center"><img src="assets/banner.svg" alt="Year-End Close: Expenses vs Sales Summary with Reconciliation Checks" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Year-End Close: Expenses vs Sales Summary with Reconciliation Checks

**Google Sheets | Dec 2026 | Freelance, year-end close for a retail business**

One all-formula summary of the year's money out against monthly sales, where every figure can be traced back to its source and is checked before the year is closed.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- At the end of the year, spending was spread across separate files: suppliers, a new branch fit-out, salaries, and small shop payments never recorded in the shift sheet.
- Sales were in yet another file.
- Nobody had one place showing the year's total money out against total sales.

## Before and after

| Before | After |
|---|---|
| Spending spread across separate files. | Money out and sales in one all-formula summary. |
| Sales in yet another file. | Every figure traceable to its own tab. |
| No single view of money out against sales. | A Checks tab proves each figure before closing the year. |

## How it works

```mermaid
flowchart LR
    S0["Supplier_Payments"] --> H["Summary"]
    S1["New_Branch_Fitout"] --> H["Summary"]
    S2["Salaries"] --> H["Summary"]
    S3["Shop_Unrecorded"] --> H["Summary"]
    S4["Monthly_Sales"] --> H["Summary"]
    H --> Z["Checks"]
    classDef hub fill:#0B2545,color:#fff,stroke:#13807A
    class H,Z hub
```

| Tab / File | What it holds |
|---|---|
| Summary | Money out in four lines next to monthly sales, with a total under each side |
| Checks | Each summary figure compared with its source: Match or Check |
| Supplier_Payments | Every payment to suppliers |
| New_Branch_Fitout | Fit-out costs itemised by type |
| Salaries, Salaries_Net, Salaries_Advances | Net salaries and advances per person per month, and total paid |
| Shop_Unrecorded | Payments made from the shop but not in the shift sheet |
| Monthly_Sales | Sales per month |

## Preview

**Year summary: money out in four lines against monthly sales**

<img src="assets/summary.png" alt="Year summary: money out in four lines against monthly sales" width="100%">

**Checks: every summary figure against its source**

<img src="assets/checks.png" alt="Checks: every summary figure against its source" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Agreed the four lines of money out: suppliers, new branch fit-out, salaries and unrecorded shop payments | Planning |
| **2** | Gave each line its own tab listing every item, so any total can be traced back | Google Sheets |
| **3** | Brought in salaries as net salary plus advances, kept separate so nothing is counted twice | SUM, cross-sheet references |
| **4** | Brought in sales month by month | VLOOKUP |
| **5** | Built the summary with money out on one side, sales on the other and a total under each | SUM, formatting |
| **6** | Added a Checks tab that compares every summary figure with its source and flags any difference | IF, conditional formatting |
| **7** | Reviewed each difference back to its source sheet before closing the year | Manual review |

## Outcome

- The year's money out and sales are in one place, all by formula.
- Every figure has its details one click away.
- Differences between files are found and explained before the year is reported.

## Key formulas

```
Suppliers total      =SUM(Supplier_Payments!D:D)
Salaries total paid  =B2+C2            (net + advances)
Monthly sales        =VLOOKUP(D2,Monthly_Sales!A:B,2,FALSE)
Check                =IF(B2-C2=0,"Match","Check")
```

## Tools used

`Google Sheets` · `SUM / SUMIF` · `VLOOKUP` · `Cross-sheet references` · `Conditional formatting`

## Try the sample

Download [`sample/year_end_summary_sample.xlsx`](sample/year_end_summary_sample.xlsx): one year of made-up payments, fit-out items, salaries and sales for a shop with 5 suppliers and 8 employees.

## Skill this project added

Closing a year: pulling several systems into one summary and reconciling every figure back to its source.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
