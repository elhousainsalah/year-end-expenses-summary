# Year-End Expenses & Sales Summary

**Google Sheets | Dec 2026 | Freelance, year-end close for a retail business**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
At the end of the year, the money spent was spread across separate files: supplier payments, the fit-out of a new branch, salaries and small payments made from the shop that were never recorded in the shift sheet. Sales were in another file. Nobody had one place showing the year's total money out against total sales.

## What the summary does
- Brings the year's **money out** into four lines: suppliers, new branch fit-out, salaries and unrecorded shop payments.
- Each line has **its own tab** with every item listed, so any total can be traced back to its source rows.
- **Salaries** show net salary and advances separately, then the total paid, so advances are not counted twice.
- **Sales** are listed month by month next to the money out, with a total under each side.
- A **Checks** tab compares every summary figure with its source and flags any difference, the same way the real summary was reviewed before closing the year.
- Everything is **formulas**: change a source row and the summary updates.

## Sheet structure
| Tab | Purpose |
|---|---|
| Summary | Money out (4 lines) and monthly sales, with totals |
| Checks | Summary vs source for each line: Match or Check |
| Supplier_Payments | Every payment to suppliers |
| New_Branch_Fitout | Fit-out costs itemised by type |
| Salaries | Net salaries, advances and total paid per person |
| Salaries_Net, Salaries_Advances | Per person, per month |
| Shop_Unrecorded | Payments made from the shop but not in the shift sheet |
| Monthly_Sales | Sales per month |

## Key formulas
```
Suppliers total      =SUM(Supplier_Payments!D:D)
Month from a date    =TEXT(A2,"mmm")
Salaries total paid  =B2+C2            (net + advances)
Monthly sales        =VLOOKUP(D2,Monthly_Sales!A:B,2,FALSE)
Check                =IF(B2-C2=0,"Match","Check")
```
In the summary, the word Total is red and its value green, so the two totals stand out.

## Sample file
[`sample/year_end_summary_sample.xlsx`](sample/year_end_summary_sample.xlsx): one year of made-up payments, fit-out items, salaries and sales for a shop with 5 suppliers and 8 employees.

## Skill this project added
Closing a year: pulling several systems into one all-formula summary and reconciling each figure back to its source before reporting it.
