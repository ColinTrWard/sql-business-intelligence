# SQL Business Intelligence Dashboard

A business intelligence project that uses SQL to query and analyze 
real-world retail sales data, then visualizes the findings in an 
interactive Tableau dashboard. Built to demonstrate SQL querying, 
data analysis, and BI visualization skills.

## Live Dashboard

🔗 [View the Interactive Tableau Dashboard](https://public.tableau.com/app/profile/colin.ward2157/viz/Superstore-Dashboard_17772991381520/SuperstoreBIDashboard?publish=yes)

## Overview

Using the Superstore Sales dataset of 9,994 transactions, this project 
builds a full BI pipeline — from raw data to a polished executive dashboard. 
SQL queries are written in Python using SQLite to answer key business 
questions, and the results are visualized in Tableau Public.

## Tech Stack

- Python 3
- SQLite
- pandas
- Tableau Public
- Jupyter Notebook

## Key Business Questions Answered

- Which regions are driving the most revenue and profit?
- Which product categories are most and least profitable?
- How have sales and profit trended over time?
- Which products generate the most profit?
- Which customer segments are most valuable?

## Key Findings

- **West region** leads in both total sales and profit margin at 21.95%
- **Central region** has a -10.41% profit margin despite $500k in sales — 
a major red flag for the business
- **Technology** is the most profitable category at 15.61% margin while 
**Furniture** lags at just 3.88%
- **Canon imageCLASS 2200 Copier** is the single most profitable product 
at $25,199 profit
- **Home Office** customers have the highest profit margin at 14.29% 
despite being the smallest segment
- Strong seasonality with Q4 (November/December) consistently being 
the highest sales period

## SQL Concepts Used

- SUM, AVG, COUNT aggregations
- GROUP BY and ORDER BY
- SUBSTR for date parsing
- Subqueries and joins
- ROUND for formatting

## Dashboard Views

1. **Sales by Region** — bar chart with profit margin color coding
2. **Sales by Category** — category comparison with margin overlay
3. **Sales Trend** — dual axis monthly line chart from 2014 onwards
4. **Top 10 Products** — horizontal bar chart colored by category
5. **Sales by Segment** — segment comparison with customer counts

## How to Run

1. Clone the repo
2. Download the Superstore dataset from Kaggle
3. Place `Sample - Superstore.csv` in the project folder
4. Install dependencies: `pip install pandas`
5. Open `sql-business-intelligence.ipynb` in Jupyter
6. Run all cells top to bottom
7. Open the CSV exports in Tableau to recreate the dashboard

## Dataset

Superstore Sales dataset sourced from Kaggle — a fictional retail 
company's sales data covering 2014-2017.
