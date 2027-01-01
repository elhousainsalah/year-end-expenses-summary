<p align="center"><img src="assets/banner.svg" alt="Year-End Close: Expenses vs Sales Summary with Reconciliation Checks" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Year-End Close: Expenses vs Sales Summary with Reconciliation Checks

**Google Sheets | Dec 2026 | Freelance, year-end close for a retail business**

One all-formula summary of the year's money out against monthly sales, where every figure can be traced back to its source and is checked before the year is closed.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

| | Real project | This demo |
|---|---|---|
| Supplier and expense accounts | 24 | 10 suppliers |
| Payments to suppliers | 41 | 100 |
| Branch fit-out items | 123 items in 13 types | 50 items in 10 types |
| People on payroll | 18 | 10 employees |
| Period | 12 months of 2026 | One year |

<sub>Real figures are counts only, from the client's sheets. No amounts, prices or names are shared.</sub>

### Project details

| | |
|---|---|
| **Role** | Designed and built it on my own as a freelance project, from the plan to the final checks |
| **Client** | A perfume retail business with a shop, a new branch being fitted out and an online team |
| **Timeline** | About a week of work spread over separate sessions, closed in December 2026 (the date is when the last task was done): first every source sheet, then the summary that combines them. Once built, the yearly totals update by themselves |
| **Inputs combined** | The supplier accounts sheet, the new branch fit-out list, the attendance and payroll workbook (salaries and monthly sales) and the shop payments that never reached the shift sheet |
| **Quality checks** | Every line on the summary is checked against its source sheet. The checks caught 4 to 10 figures that were fixed before the year was closed, confirmed that a salaries line inside the supplier sheet was a separate item and not counted twice, and that a low sales month was real and not a data error |
| **Used by** | The business owner, to see the whole year of money out against sales on one page |

## Contents

[Problem](#the-problem) · [Questions](#questions-this-project-answers) · [Answers](#how-each-question-is-answered) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem

At the end of 2026 a perfume retailer's money was spread over separate sheets: 24 supplier accounts, a new branch fit-out with 123 items, payroll for 18 people, and shop payments that never reached the shift sheet. There was no single page showing the year's money out against sales, and no proof the totals were right.

## Questions this project answers

1. How much was paid to suppliers, month by month and in total?
2. What did the new branch fit-out cost, and on what?
3. What did salaries cost for the year, including advances?
4. Which shop payments were never recorded, and how much were they?
5. What was total money out against sales, and does every figure match its source?

## How each question is answered

### 1. How much was paid to suppliers, month by month and in total?

Every supplier payment is listed with its date, month, supplier and method, and totalled by formula for the summary.

- **This demo:** 100 payments to 10 suppliers, 15,500,000 in total.
- **Where in the sheet:** `Supplier_Payments`

### 2. What did the new branch fit-out cost, and on what?

Each fit-out item is listed with its type as a coloured dropdown, so the cost can be read by type of work as well as in total.

- **Real project:** 123 items in 13 types.
- **This demo:** 50 items in 10 types, 810,000 in total.
- **Where in the sheet:** `New_Branch_Fitout`

### 3. What did salaries cost for the year, including advances?

Net salaries and advances are kept in two month-by-month grids and added per employee, so advances are never counted twice.

- **This demo:** 10 employees over 12 months, 1,072,700 net + 35,000 advances = 1,107,700.
- **Where in the sheet:** `Salaries_Net` · `Salaries_Advances` · `Salaries`

### 4. Which shop payments were never recorded, and how much were they?

Payments made from the shop cash that never reached the shift sheet are collected in one list, so they are counted in the year instead of lost.

- **This demo:** 10 payments, 9,450 in total.
- **Where in the sheet:** `Shop_Unrecorded`

### 5. What was total money out against sales, and does every figure match its source?

The summary puts money out by type beside sales by month. A checks tab compares every summary total with its source list and shows Match or a difference.

- **Real project:** the checks caught 4 to 10 figures that were fixed before the year was closed.
- **This demo:** 17,427,150 out against 18,290,000 in sales (862,850 difference), with all 5 checks showing Match.
- **Where in the sheet:** `Summary` · `Checks`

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
| Monthly_Sales | Sales per month |
| Supplier_Payments | Every payment to suppliers |
| New_Branch_Fitout | Fit-out costs itemised by type |
| Salaries, Salaries_Net, Salaries_Advances | Net salaries and advances per person per month, and total paid |
| Shop_Unrecorded | Payments made from the shop but not in the shift sheet |
| Checks | Each summary figure compared with its source: Match or Check |
| Summary | Money out in four lines next to monthly sales, with a total under each side |

## Preview

**Year summary: money out in four lines against monthly sales**

<img src="assets/summary.png" alt="Year summary: money out in four lines against monthly sales" width="100%">

**Checks: every summary figure against its source**

<img src="assets/checks.png" alt="Checks: every summary figure against its source" width="100%">

## Walkthrough: every tab in order

The same order the work is done in. All data is made up.

**1. Monthly sales**

Sales for each month of the year.

<img src="assets/walkthrough/01-monthly-sales.png" alt="1. Monthly sales" width="100%">

**2. Supplier payments**

Every payment to suppliers through the year, with the method as a coloured dropdown.

<img src="assets/walkthrough/02-supplier-payments.png" alt="2. Supplier payments" width="100%">

**3. New branch fit-out**

Each fit-out cost for the new branch, grouped by type.

<img src="assets/walkthrough/03-new-branch-fitout.png" alt="3. New branch fit-out" width="100%">

**Fit-out type dropdown**

Ten types, each in its own colour: glass and mirrors, electrical works, lighting, flooring, shelving, security cameras, paint and finishing, air conditioning, signage and furniture.

<img src="assets/walkthrough/03b-fitout-type-dropdown.png" alt="Fit-out type dropdown" width="100%">

**4. Net salaries**

Net salary paid to each employee each month.

<img src="assets/walkthrough/04-salaries-net.png" alt="4. Net salaries" width="100%">

**5. Salary advances**

Advances paid to each employee each month, kept apart from net salary.

<img src="assets/walkthrough/05-salaries-advances.png" alt="5. Salary advances" width="100%">

**6. Salaries total**

Net salaries plus advances per employee for the year.

<img src="assets/walkthrough/06-salaries-total.png" alt="6. Salaries total" width="100%">

**7. Unrecorded shop payments**

Payments made from the shop that were not recorded in the shift sheet, collected so nothing is missed.

<img src="assets/walkthrough/07-shop-unrecorded.png" alt="7. Unrecorded shop payments" width="100%">

**8. Checks**

Every total in the summary compared with its source list. Match means the numbers agree.

<img src="assets/walkthrough/08-checks.png" alt="8. Checks" width="100%">

**9. Summary**

The year on one page: money out by type, sales by month, and sales minus money out.

<img src="assets/walkthrough/09-summary.png" alt="9. Summary" width="100%">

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

Download [`sample/year_end_summary_sample.xlsx`](sample/year_end_summary_sample.xlsx): one year of made-up data for a shop with 10 suppliers (100 payments), 50 fit-out items and 10 employees.

## Keywords

`year-end closing` · `expense summary` · `financial reconciliation` · `cash out vs sales` · `audit checks` · `small business accounting` · `financial reporting` · `Google Sheets` · `Excel`

## Skill this project added

Closing a year: pulling several systems into one summary and reconciling every figure back to its source.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
