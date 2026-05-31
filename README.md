# Financial Market ETL Warehouse & Risk Analytics 

## Project Overview

This project is an end-to-end financial market analytics platform built to extract, transform, warehouse, analyze, and visualize stock market data using Python, MySQL, SQL, and Power BI.

The project simulates how modern financial institutions process market data into actionable intelligence for traders, analysts, portfolio managers, and business executives.

The workflow begins with live market extraction from yFinance, followed by ETL processing, warehouse modeling, SQL analytics, and finally interactive executive dashboards in Power BI.

This is not just a dashboard project. It is a complete financial analytics ecosystem covering:

* API Data Extraction
* ETL Engineering
* Data Warehousing
* Financial Analytics
* Risk Modeling
* Executive Dashboard Development

---

# Business Problem

Financial market data is highly volatile, large in volume, and difficult to interpret in raw format.

Organizations and investors need systems that can:

* Monitor market performance
* Track volatility and downside risk
* Analyze stock behavior over time
* Compare risk-adjusted performance
* Detect abnormal market movements
* Support portfolio and investment decisions

This project solves that by building a structured analytics pipeline that transforms raw market data into decision-ready insights.

---

# Tools & Technologies Used

## Data Engineering & ETL

* Python
* Jupyter Notebook
* Pandas
* NumPy
* SQLAlchemy
* PyMySQL

## Data Warehouse & Database

* MySQL
* SQL

## Data Visualization & BI

* Power BI
* DAX

## Data Source

* yFinance API

## Version Control

* GitHub

---

# Project Architecture

```text
yFinance API
↓
Python Extraction Layer
↓
Raw Data Storage
↓
Data Cleaning & Transformation
↓
Feature Engineering
↓
MySQL Warehouse
↓
SQL Analytics
↓
Power BI Reporting Layer
↓
Executive Financial Dashboards
```

---

# Data Source

The project uses historical stock market data extracted from yFinance.

Selected stocks include:

* TSLA
* AAPL
* MSFT
* AMZN
* GOOGL

The dataset contains:

* Trading Date
* Open Price
* High Price
* Low Price
* Close Price
* Adjusted Close
* Trading Volume
* Stock Ticker

---

# ETL Pipeline

## 1. Data Extraction

Historical stock market data was extracted directly from yFinance using Python.

The extraction process automated:

* Multi-stock retrieval
* Historical date filtering
* API integration
* Dataset consolidation

Output:

```text
market_data_raw.csv
```

---

## 2. Data Cleaning & Transformation

The raw market dataset was cleaned and transformed for analytics.

Transformation tasks included:

* Date standardization
* Missing value handling
* Duplicate removal
* Data type correction
* Column normalization
* Feature engineering

Created metrics included:

* Daily Return %
* 7-Day Moving Average
* 30-Day Moving Average
* Volatility (7D)
* Trading Value
* Price Range
* Price Change %
* Absolute Return

Output:

```text
market_data_processed.csv
```

---

## 3. Financial Feature Engineering

Advanced financial and risk metrics were generated for deeper analysis.

These included:

* Sharpe Ratio
* Sortino Ratio
* Calmar Ratio
* Value at Risk (VaR)
* Conditional Value at Risk (CVaR)
* Downside Deviation
* Max Drawdown
* Annualized Volatility
* Volatility Regime Classification

This transformed the project from simple stock analysis into institutional-style risk analytics.

---

## 4. Data Warehouse Modeling

The transformed dataset was modeled into a dimensional warehouse structure.

Created warehouse tables:

```text
dim_company
dim_date
fact_market_prices
```

This improved:

* Query performance
* Data organization
* Analytical scalability
* Dashboard optimization

---

## 5. MySQL Warehouse Loading

Warehouse tables were loaded into MySQL using Python and SQLAlchemy.

Database:

```text
financial_market_warehouse
```

The warehouse layer supports structured SQL analytics and scalable reporting.

---

## 6. SQL Analytics

SQL queries were used to analyze:

* Best performing stocks
* Most volatile stocks
* Trading value concentration
* Monthly performance trends
* Top risk days
* Market drawdowns
* Risk-adjusted stock performance

This demonstrates both BI and database analytics capability.

---

# Key Financial Metrics

The project includes advanced financial and risk metrics such as:

* Total Trading Value
* Average Daily Return
* Average Volatility
* Trading Days
* Total Return %
* Best Single-Day Return
* Worst Single-Day Return
* Sharpe Ratio
* Sortino Ratio
* Calmar Ratio
* Value at Risk (VaR)
* CVaR
* Max Drawdown
* Downside Deviation
* Annualized Volatility
* Absolute Return
* Volatility Regime
* Stock Correlation Matrix

---

# Power BI Dashboards

---

# Dashboard 1: Executive Overview Dashboard

<img width="1449" height="814" alt="page 1" src="https://github.com/user-attachments/assets/2f906fb3-bbe9-4917-8d9a-d3a6fc6e1f42" />

The Executive Overview Dashboard provides a high-level summary of market performance and trading activity.

## Dashboard Features

* Total Trading Value
* Average Daily Return
* Average Volatility
* Best Performing Stock
* Worst Performing Stock
* Total Trading Days
* Market Return Trend
* Trading Value by Stock
* Trading Value Contribution
* Return Ranking
* Volatility Ranking
* Best & Worst Single-Day Returns
* Executive Insights Section

## Key Insights

* TSLA delivered the strongest returns while also showing the highest volatility.
* AAPL contributed the largest share of total trading value.
* MSFT showed the most stable market behavior with lower volatility.

---

# Dashboard 2: Market Trends & Performance Deep Dive

<img width="1445" height="811" alt="page 2" src="https://github.com/user-attachments/assets/8b207e16-6383-4a9b-893e-f073d3cdd7de" />

This dashboard focuses on historical trends, return behavior, and market movement analysis.

## Dashboard Features

* Market Average Daily Return Trend
* Trading Value Trend by Stock
* Market Volatility Trend
* Daily Return Distribution
* Sharpe Ratio Ranking
* Monthly Return Heatmap

## Key Insights

* Market performance varied significantly across different months.
* Certain stocks consistently delivered stronger risk-adjusted returns.
* Volatility spikes aligned with major return fluctuations.

---

# Dashboard 3: Risk Analysis & Insights
<img width="1447" height="819" alt="page 3" src="https://github.com/user-attachments/assets/9abc8623-6db7-4892-ae68-671bf58d3199" />


This dashboard focuses on downside risk, volatility exposure, and market stress analysis.

## Dashboard Features

* Market Volatility
* Calmar Ratio
* Value at Risk
* Downside Deviation
* Max Drawdown
* Volatility Regime
* Volatility Over Time
* Drawdown Trend
* Risk Distribution by Stock
* Risk Summary Table
* Correlation Matrix
* Volatility by Stock Over Time
* VaR Trend
* Top Risk Days by Absolute Return

## Key Insights

* TSLA contributed significantly to overall market risk.
* Market conditions shifted between moderate and high volatility regimes.
* Correlation analysis showed strong relationships between major technology stocks.

---

# Dashboard 4: Stock Performance Summary
<img width="1449" height="808" alt="page 4" src="https://github.com/user-attachments/assets/1353b611-e06f-4b4e-8222-3c49e02b38fa" />


This dashboard provides a comparative stock-level performance analysis.

## Dashboard Features

* Annualized Volatility
* Market Volatility
* Sharpe Ratio
* Sortino Ratio
* Calmar Ratio
* Max Drawdown
* Total Return %
* Value at Risk
* Best Single-Day Return
* Volatility Regime Classification

## Key Insights

* Stocks delivered significantly different return-to-risk profiles.
* Some stocks achieved stronger returns with lower downside exposure.
* Risk-adjusted performance varied heavily across market periods.

---

# Business Value

This project helps organizations and investors:

* Monitor market performance
* Analyze trading behavior
* Detect volatility spikes
* Understand downside risk
* Compare stock performance
* Support investment decisions
* Evaluate risk-adjusted returns
* Track market stress periods

---

# What This Project Demonstrates

This project demonstrates practical capability in:

## Data Engineering

* API integration
* ETL pipeline development
* Data cleaning
* Feature engineering

## Data Warehousing

* Dimensional modeling
* Warehouse loading
* SQL analytics

## Financial Analytics

* Risk modeling
* Volatility analysis
* Drawdown analysis
* Correlation analysis
* Risk-adjusted performance metrics

## Business Intelligence

* Power BI dashboard development
* Executive reporting
* DAX calculations
* Financial storytelling
* Interactive analytics

---

# Folder Structure

```text
Financial_Market_ETL_Warehouse_Analytics/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── exports/
│
├── notebooks/
│   ├── 01_data_extraction.ipynb
│   ├── 02_data_transformation.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_warehouse_loading.ipynb
│   ├── 05_sql_analytics.ipynb
│   └── 06_powerbi_export.ipynb
│
├── sql/
│
├── dashboards/
│
├── images/
│
└── README.md
```

---

# Final Summary

This project transforms raw financial market data into a complete enterprise-style analytics platform.

The workflow demonstrates the full modern analytics lifecycle:

```text
API Extraction
→ ETL Engineering
→ Warehouse Modeling
→ SQL Analytics
→ Risk Modeling
→ Executive Dashboarding
```

The result is a scalable financial analytics solution capable of monitoring market behavior, volatility, risk exposure, and stock performance through interactive business intelligence dashboards.

This project combines data engineering, financial analytics, SQL, and business intelligence into a single production-style portfolio solution.
