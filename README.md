# Year-End Close: Expenses vs Sales Summary with Reconciliation Checks

**Google Sheets | Dec 2026 | Freelance, year-end close for a retail business**

One all-formula summary of the year's money out against monthly sales, where every figure can be traced back to its source and is checked before the year is closed.

> **Note:** This is a demo rebuilt with made-up data. It shows how the real system was designed and built; no client or employer data is included.

## The problem it solved

- At the end of the year, spending was spread across separate files: suppliers, a new branch fit-out, salaries, and small shop payments never recorded in the shift sheet.
- Sales were in yet another file.
- Nobody had one place showing the year's total money out against total sales.

## What's inside

| Tab / File | What it holds |
|---|---|
| Summary | Money out in four lines next to monthly sales, with a total under each side |
| Checks | Each summary figure compared with its source: Match or Check |
| Supplier_Payments | Every payment to suppliers |
| New_Branch_Fitout | Fit-out costs itemised by type |
| Salaries, Salaries_Net, Salaries_Advances | Net salaries and advances per person per month, and total paid |
| Shop_Unrecorded | Payments made from the shop but not in the shift sheet |
| Monthly_Sales | Sales per month |

## How I built it

| Step | What I did | Tools |
|---|---|---|
| 1 | Agreed the four lines of money out: suppliers, new branch fit-out, salaries and unrecorded shop payments | Planning |
| 2 | Gave each line its own tab listing every item, so any total can be traced back | Google Sheets |
| 3 | Brought in salaries as net salary plus advances, kept separate so nothing is counted twice | SUM, cross-sheet references |
| 4 | Brought in sales month by month | VLOOKUP |
| 5 | Built the summary with money out on one side, sales on the other and a total under each | SUM, formatting |
| 6 | Added a Checks tab that compares every summary figure with its source and flags any difference | IF, conditional formatting |
| 7 | Reviewed each difference back to its source sheet before closing the year | Manual review, AI assistant (Claude) |

## Result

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

Google Sheets, SUM / SUMIF, VLOOKUP, Cross-sheet references, Conditional formatting, AI assistant (Claude)

## Try the sample

Download [`sample/year_end_summary_sample.xlsx`](sample/year_end_summary_sample.xlsx): one year of made-up payments, fit-out items, salaries and sales for a shop with 5 suppliers and 8 employees.

## Skill this project added

Closing a year: pulling several systems into one summary and reconciling every figure back to its source.
