# E-Commerce Sales Analytics Pipeline & Dashboard

## Business Problem
Retail teams lacked visibility into sales trends, category performance, and revenue KPIs. 
This project builds an end-to-end data pipeline and interactive dashboard to answer:
- Which product categories drive the most revenue?
- What are the month-over-month growth trends?
- Which regions are underperforming?

## Dataset
- 500,000+ transaction records
- Fields: Order ID, Product, Category, Region, Date, Revenue, Quantity

## Tech Stack
Python (Pandas, NumPy) | SQL | Power BI | Star Schema

## Methodology
1. Data ingestion and cleaning using Python (Pandas)
2. Null handling, deduplication, type casting
3. Star schema design — fact table + dimension tables
4. Loaded into SQL database, queried for aggregations
5. Connected to Power BI for interactive dashboards

## Key Insights
- Top 3 categories contribute 68% of total revenue
- Q4 shows 34% higher sales volume vs Q1 average
- West region underperforms by 22% vs national average
- Returns spike in Electronics category post-holiday season

## Tools Used
`Python` `SQL` `Power BI` `Pandas` `NumPy` `Star Schema`
