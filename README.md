# E-Commerce Sales Analytics with SQL

A guided data analytics project using a real UK online retailer's transaction dataset, SQLite, and an interactive Plotly dashboard.

**[View the interactive dashboard](https://saqqr.github.io/e-commerce-sql-analytics/)**

## Data Source
[Online Retail — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail), Chen, D. (2015), [DOI](https://doi.org/10.24432/C5BW33), licensed under CC BY 4.0. The dataset contains 541,909 transaction lines from December 2010 to December 2011.

## SQL Analysis
- Distinguished invoice counts from transaction-line counts using COUNT and DISTINCT.
- Created a filtered SQL view for positive-value, non-cancellation lines.
- Calculated gross positive sales, ranked international markets, and analyzed monthly growth using CTEs and the LAG window function.
- Investigated cancellations and compared gross and net product quantities.
- Calculated repeat-purchase invoice rates for identified customers.

## Key Findings
- £10.67 million in gross positive sales across 19,960 positive-sales invoices, before returns and cancellations are offset.
- November 2011 had the highest full-month sales and 30.69% month-over-month growth.
- Netherlands was the top international market outside the UK by positive sales.
- A recorded order for 80,995 units was canceled shortly afterward. After offsetting negative quantities, Popcorn Holder led the net-unit ranking with 56,450 units.
- 65.58% of identified customers had more than one positive-sales invoice during the period.

## Limitations
Approximately 25% of positive-sales lines had missing customer IDs. Customer repeat rates apply only to identified customers. December 2011 is incomplete and was excluded from monthly comparisons. Gross sales are not net revenue, and the numeric stock-code filter is a heuristic for excluding non-product charges.

## How to Run
1. Download and extract the dataset from UCI.
2. Open [the notebook](E_Commerce_SQL_Analytics.ipynb) in Google Colab.
3. Upload `Online Retail.xlsx` to the Colab Files panel.
4. Run the notebook from top to bottom. The final cell exports `index.html`, the standalone interactive dashboard.

## Tools and Skills
SQL (SQLite), Python, pandas, data cleaning, EDA, KPI analysis, aggregate functions, CTEs, window functions, Plotly, and GitHub Pages.
