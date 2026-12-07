# Online Retail Data Cleaning, EDA & SQL Analytics

## Project Overview

This project explores the UCI Online Retail dataset to identify sales trends, customer purchasing behaviour, product performance, and return patterns.

The project combines Python-based data cleaning and exploratory data analysis (EDA) with SQL analytics using SQLite.

## Objectives

- Clean and prepare real-world retail transaction data.
- Perform exploratory data analysis using Python.
- Analyse monthly revenue and product performance.
- Identify high-value customers and important markets.
- Examine returns and cancellations.
- Validate SQL results against Pandas calculations.
- Demonstrate SQL querying and database optimization.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL
- SQLite
- Jupyter Notebook

## Project Structure

```text
02-data-cleaning-eda/
│
├── 01_online_retail_data_cleaning_eda.ipynb
├── data/
│   └── sql/
│       └── (local CSV and SQLite database)
├── notebooks/
├── sql/
├── src/
│   └── sqlite_database.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

**Source:** UCI Online Retail Dataset

The dataset contains retail transactions from December 2010 to December 2011.

The cleaned dataset contains:

- 536,639 transaction records
- 10 columns
- 4,372 identifiable customers
- 38 countries

The original and generated data files are excluded from GitHub where appropriate.

## Python EDA Highlights

- Removed 5,268 duplicate records.
- Examined missing values and data quality.
- Analysed sales distributions and outliers.
- Identified important products and customer segments.
- Explored country-level revenue contributions.

## SQL Analytics

Created a SQLite database containing 536,639 cleaned transaction records.

SQL concepts demonstrated:

- SELECT, WHERE and ORDER BY
- GROUP BY and aggregate functions
- CASE WHEN conditional aggregation
- Common Table Expressions (CTEs)
- Window functions
- ROW_NUMBER() and cumulative calculations
- Database indexing
- EXPLAIN QUERY PLAN
- Query performance comparison

### Business Analysis

- Monthly sales revenue
- Top-performing products
- Country-wise revenue
- Top customers by revenue
- Sales versus returns
- Monthly gross sales and net revenue
- Cumulative revenue
- Customer ranking

## SQL Validation and Optimization

Cross-validated monthly revenue calculations between SQLite and Pandas.

**Validation result:** All 13 monthly revenue values matched exactly.

Created four database indexes:

- InvoiceDate
- CustomerID
- Country
- TransactionType

A sample indexed query executed in approximately 10.233 ms, compared with 92.064 ms for the corresponding non-indexed query in the measured run.

Both queries returned 2,085 records. Execution times may vary depending on hardware and caching.

## Key Findings

- The United Kingdom contributed the largest share of sales revenue.
- November 2011 recorded the highest monthly gross sales.
- A small group of high-value customers contributed substantially to revenue.
- Returns and cancellations had a measurable impact on net revenue.
- SQL and Pandas produced matching monthly revenue calculations.

## How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Download the UCI Online Retail dataset.
4. Place the Excel dataset in the project's `data/` directory.
5. Open and run the EDA notebook.
6. Use the cleaned dataset to build the SQLite database through `src/sqlite_database.ipynb`.

Install dependencies:

```bash
pip install -r requirements.txt
```

The SQL notebook expects the cleaned CSV at:

```text
data/sql/online_retail_cleaned.csv
```

The generated SQLite database is stored locally at:

```text
data/sql/online_retail.db
```

These generated data files are excluded from GitHub.

## Conclusion

This project demonstrates an end-to-end data analytics workflow, combining data cleaning, exploratory analysis, SQL-based business analysis, validation, and database optimization.

It highlights practical skills in Python, SQL, data analysis, and extracting actionable insights from real-world business data.


