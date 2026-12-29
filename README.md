# Superstore Retail Sales — Exploratory Data Analysis

Datheon Data Analytics Internship · Task 1

An exploratory analysis of Superstore retail sales (2015–2018) covering
customer purchase volume, monthly seasonality, category-wise revenue, and
discount sensitivity. The notebook documents the full workflow: data
profiling, cleaning decisions with reasons, analysis, charts, and annotated
business findings with recommendations.

## Key results

- Raw file: 10,800 rows. After removing 806 incomplete or non-order records,
  **9,994 valid order lines** remain.
- **Total sales:** $2,297,200.86 · **Total profit:** $286,397.02 ·
  **Profit margin:** 12.47%
- **5,009 orders** from **793 customers** (counted as distinct IDs, not rows).

## Main findings

1. **Furniture revenue does not convert into profit.** Furniture is 32.3% of
   sales ($742,000) but earns only a 2.49% margin, versus about 17% for
   Technology and Office Supplies. Tables (-$17,725, -8.56% margin) and
   Bookcases (-$3,473) are the loss-makers; Chairs and Furnishings are
   profitable. Machines also need attention: $189,239 in sales at 1.79% margin.
2. **Discounting has a clear cliff at 30%.** No-discount orders earn a 29.51%
   margin and 20% discount is still profitable (11.82%), but every discount
   level from 30% upward loses money. Recommendation: cap discounts at 20%
   unless specifically approved.
3. **Sales are strongly seasonal.** Averaged over 2015–2018, November is the
   strongest month ($88,115 average sales), December has the highest average
   profit ($10,842), and February is weakest ($14,938) — November sales are
   roughly 6× February's. Plan inventory and staffing for September–December.
4. **Purchase volume is not profitability.** The Consumer segment drives
   50.56% of revenue but has the lowest margin (11.55%) and order value
   ($449); Home Office is smallest (18.70%) with the highest margin (14.03%).
   The top 10 of 793 customers contribute only about 6.7% of sales, yet the
   largest customer by sales ($25,043) generated a $1,981 loss.
5. **The Central region underperforms.** The West earns a 14.94% margin on
   $725,458 in sales, while Central earns only 7.92% on $501,240 — less profit
   than the South despite higher sales. Central pricing, product mix, and
   discounting should be reviewed against West practices.
6. **Data quality matters before reporting.** The raw extract mixed 806
   incomplete or non-order records into the order data. Validating extracts
   before they reach management reports prevents understated or distorted
   totals.

## Files

- `Datheon_Task1_Superstore_EDA.ipynb` — the analysis notebook (profiling,
  cleaning, charts, annotated findings, executive takeaways)
- `superstore_sales.csv` — the dataset the notebook reads

## Tools

Python (Pandas, NumPy, Matplotlib, Seaborn) in a Jupyter Notebook.

## How to run

Keep the notebook and `superstore_sales.csv` in the same folder, then run all
cells from top to bottom. The notebook was verified with a fresh
restart-and-run-all before submission.

## Author

Khadim Hussain — [github.com/Khadimhussain-analyst](https://github.com/Khadimhussain-analyst)
