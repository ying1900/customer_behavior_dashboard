# Customer Behavior Analysis

A data analysis project that explores customer shopping behavior using Python, PostgreSQL, and Power BI.

## Project Overview

This project analyzes a customer shopping dataset to uncover insights about revenue, product performance, subscriptions, and customer segments. The workflow covers data cleaning in Python, storage in PostgreSQL, SQL analysis, and visualization in Power BI.

## Tools Used

- **Python (Jupyter Notebook)** — data cleaning and loading
- **PostgreSQL + pgAdmin** — database storage and SQL analysis
- **Power BI** — interactive dashboard and visualization

## Project Structure

```
├── Data_Cleaning.ipynb              # Python notebook for cleaning and loading data
├── customer_shopping_behavior.csv   # Raw dataset
├── customer_behavior.sql            # SQL queries for analysis
├── customer_behavior_dashboard.pbix # Power BI dashboard
└── README.md
```

## Data Cleaning (Python)

The raw CSV was cleaned and loaded into PostgreSQL using pandas and SQLAlchemy:

- Handled missing values in `review_rating` using median per category
- Converted categorical columns to appropriate types
- Loaded the cleaned data into a PostgreSQL table called `customer`

## SQL Analysis

Ten business questions were answered using PostgreSQL:

1. **Total revenue by gender**
2. **Discount users who spent above average**
3. **Top 5 products by review rating**
4. **Average purchase amount: Standard vs Express shipping**
5. **Do subscribed customers spend more?**
6. **Top 5 products with highest discount rate**
7. **Customer segmentation** — New, Returning, Loyal
8. **Top 3 most purchased products per category** (window function)
9. **Repeat buyers and subscription likelihood**
10. **Revenue contribution by age group**

## Power BI Dashboard

The dashboard includes:

- Total customers, revenue, and review rating KPIs
- Revenue and sales breakdown by category
- Subscriber vs non-subscriber split
- Filters for gender, subscription status, category, and shipping type

## How to Run

1. Install PostgreSQL and pgAdmin
2. Run `Data_Cleaning.ipynb` to clean and load the CSV into PostgreSQL
3. Open pgAdmin and run queries from `customer_behavior.sql`
4. Open `customer_behavior_dashboard.pbix` in Power BI Desktop and connect to your local PostgreSQL database

## Database Connection Settings

- **Host:** localhost
- **Port:** 5432
- **Database:** customer_behavior
- **Username:** postgres
- **Password:** *(none)*
