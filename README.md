# Customer Segmentation for Personalized Banking Services

## Overview

A data-analysis project that generates synthetic banking data, performs customer segmentation using MySQL, and visualizes the resulting customer segments with Tableau.

The project uses 800 synthetic customer profiles and 8,000 transactions to demonstrate data generation, SQL analysis, customer segmentation, ranking, and visualization.

## Key Features

- Generated 800 synthetic customer profiles with Pandas and NumPy
- Created 8,000 transaction records across POS, online, and ATM categories
- Stored customer profiles, product details, and transactions in relational MySQL tables
- Calculated transaction counts and total spending for each customer
- Applied spending thresholds to classify customers into High, Medium, and Low Value segments
- Ranked customers by total spending using the SQL `RANK()` window function
- Created a Tableau workbook for segment and customer behavior analysis
- Exported a final customer-level segmentation dataset

## Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- MySQL
- SQL
- Tableau

## Dataset

The project contains three generated CSV datasets:

- `Data/customers.csv`
- `Data/products.csv`
- `Data/transactions.csv`

### Customers

`customers.csv` contains customer demographics and account information:

- Customer ID
- Age
- Gender
- City
- Account type
- Tenure in years

### Products

`products.csv` contains customer product information:

- Customer ID
- Credit-card status
- Loan amount
- Insurance status

### Transactions

`transactions.csv` contains transaction records:

- Transaction ID
- Customer ID
- Transaction date
- Transaction amount
- Transaction category

The final output is stored in `customer_segmentation_final.csv`. It combines customer profiles, product information, transaction counts, total spending, average transaction amount, spending rank, and customer segment.

## Customer Segmentation

The SQL analysis calculates each customer's transaction count and total spending. It then assigns a segment using the following thresholds:

| Segment | Total Spending |
|---|---:|
| High Value | 235,000 or more |
| Medium Value | 117,750 to below 235,000 |
| Low Value | Below 117,750 |

The spend-ranking query uses the SQL `RANK()` window function.


## Data and Limitations

- The datasets contain synthetic data and do not represent real customers or banking activity.
- The generated values and spending thresholds are demonstration examples, not validated banking rules.
- The notebook uses generated medium-sized datasets, while the repository includes prepared CSV files under Data/.
- The MySQL script contains a Windows-specific file-import path that must be adjusted for the local environment.
- Re-running the notebook does not automatically replace the prepared CSV files.
- This project demonstrates an analytical workflow rather than a production banking recommendation system.

## Project Files

```text
.
├── data_generation.ipynb
├── customer_segmentation_final.csv
├── Data/
│   ├── customers.csv
│   ├── products.csv
│   └── transactions.csv
├── SQL/
│   └── schema.sql
├── Tableau/
│   └── Customer Segmentation for Personalized Banking.twbx
└── README.md
