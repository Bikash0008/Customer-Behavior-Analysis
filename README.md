# Customer Shopping Behavior Analysis
Analyzed retail consumer shopping behavior using Python, PostgreSQL, and Power BI to identify purchasing trends, customer segments, discount impact, and revenue patterns. Built interactive dashboards and SQL-driven insights to support marketing, loyalty, and product strategy decisions.

## Overview

This project focuses on analyzing retail customer shopping behavior to uncover purchasing trends, customer preferences, and revenue-driving factors. The analysis was performed using Python, SQL, PostgreSQL, and Power BI to support data-driven business decisions related to marketing, customer engagement, and product strategy.

The project includes:

* Data cleaning and preprocessing in Python
* Exploratory Data Analysis (EDA)
* SQL-based business analysis using PostgreSQL
* Interactive Power BI dashboard creation
* Business insights and recommendations
* Final report and presentation preparation

---

# Business Problem

A retail company wants to better understand customer shopping behavior across demographics, product categories, and purchasing patterns. The goal is to identify factors such as discounts, customer reviews, seasonal trends, and payment methods that influence customer decisions and repeat purchases.

---

# Dataset

The dataset contains retail customer transaction records and shopping behavior information.

### Dataset Summary

* Total Records: 3,900
* Total Features: 18
* Customer demographics
* Product categories
* Purchase amounts
* Review ratings
* Subscription status
* Shipping types
* Payment methods
* Seasonal purchase trends

---

# Tools & Technologies

| Tool / Technology | Purpose                           |
| ----------------- | --------------------------------- |
| Python            | Data cleaning & preprocessing     |
| Pandas & NumPy    | Data manipulation                 |
| PostgreSQL        | SQL database management           |
| pgAdmin           | SQL query execution               |
| SQLAlchemy        | Python-PostgreSQL connection      |
| Power BI          | Dashboard & visualization         |
| Gamma             | Presentation creation             |
| GitHub            | Version control & project hosting |

---

# Project Workflow

## 1. Data Loading

* Imported dataset into Jupyter Notebook using pandas
* Inspected dataset structure and columns

---

## 2. Exploratory Data Analysis (EDA)

Performed:

* Statistical summaries
* Missing value analysis
* Data distribution analysis
* Customer behavior exploration

Functions used:

* `head()`
* `info()`
* `describe()`
* `isnull()`

---

## 3. Data Cleaning & Preprocessing

Tasks performed:

* Handling missing values
* Converting column names into snake_case
* Feature engineering
* Age group segmentation
* Purchase frequency mapping
* Removing unnecessary columns
* Data type conversion

---

## 4. PostgreSQL Database Integration

* Connected Python with PostgreSQL using SQLAlchemy
* Exported cleaned dataset into PostgreSQL
* Executed SQL queries in pgAdmin

---

# SQL Analysis

Business-oriented SQL queries were performed to analyze:

* Revenue by gender
* Customer segmentation
* Discount effectiveness
* Subscription behavior
* Product popularity
* Revenue contribution by age group
* Repeat customer analysis
* Product ranking using window functions

SQL concepts used:

* Aggregation
* CASE statements
* Subqueries
* CTEs
* Window Functions
* ROW_NUMBER()

---

# Power BI Dashboard

<img width="1233" height="706" alt="image" src="https://github.com/user-attachments/assets/daf3fe0f-1706-4ddb-b2a0-e754e7396a7c" />


## Dashboard Features

* KPI Cards
* Revenue Analysis
* Sales Analysis
* Category-wise Performance
* Age Group Analysis
* Customer Segmentation
* Interactive Slicers & Filters

## KPI Metrics

* Total Customers
* Average Purchase Amount
* Average Review Rating

---

# Key Insights

* Male customers contributed the highest revenue
* Young Adult customers generated the highest sales
* Clothing category produced the highest revenue
* Loyal customers formed the majority of the customer base
* Several products showed high discount dependency
* Most repeat buyers were non-subscribers

---

# Business Recommendations

* Focus marketing campaigns on high-revenue customer segments
* Improve loyalty and subscription programs
* Promote highly rated products
* Use targeted discount strategies
* Prioritize high-performing product categories

---

# Results

The project successfully identified customer purchasing trends, customer loyalty patterns, product performance, and revenue-driving factors. The analysis helped uncover opportunities for targeted marketing, customer retention, and business optimization.

---

# How to Run the Project

## Step 1: Clone the Repository

git clone <repository-link>


## Step 2: Install Required Libraries

pip install pandas numpy sqlalchemy psycopg2 powerbi


## Step 3: Run Jupyter Notebook

Open:
Customer_behaviour_trends.ipynb


## Step 4: Connect PostgreSQL

Update database credentials in the notebook:

create_engine('postgresql+psycopg2://username:password@localhost:5432/database_name')

## Step 5: Run SQL Queries

Execute SQL scripts using:

* PostgreSQL
* pgAdmin
* MySQL
* SQL Server

---

## Step 6: Open Power BI Dashboard

Open the `.pbix` file in Power BI Desktop to explore interactive visualizations.

---

# Project Deliverables

* Python Notebook (`.ipynb`)
* SQL Query File (`.sql`)
* Power BI Dashboard (`.pbix`)
* Final Report (`.docx/.pdf`)
* Presentation Slides
* GitHub Repository

---

# Author

Bikash Barik

---

