# OLIST E-Commerce Performance Analytics

An end-to-end e-commerce analytics project built using **Python, MySQL, SQL, and Power BI** to analyze sales performance, customer behavior, and seller performance.

The project transforms raw OLIST e-commerce data into business-ready analysis and an interactive three-page Power BI dashboard.

---

## 📊 Project Overview

This project analyzes an e-commerce dataset containing orders, customers, products, sellers, payments, reviews, and geographic information.

The analysis focuses on three major business areas:

- Overall business performance
- Customer behavior and retention
- Seller performance and revenue concentration

The project follows an end-to-end analytics workflow:

**Python → MySQL → SQL → Power BI**

---

## 🎯 Business Objectives

The project aims to answer key business questions such as:

- How is overall revenue and order performance changing over time?
- Which customer states generate the most revenue?
- Which product categories contribute the most revenue?
- What is the customer retention and repeat-purchase behavior?
- How frequently do customers place orders?
- How is customer acquisition changing over time?
- Which sellers generate the highest revenue and order volume?
- How concentrated is revenue among the largest sellers?
- How is the active seller base changing over time?

---

## 🗂️ Dataset

The project uses the following OLIST datasets:

| Dataset | Description |
|---|---|
| `olist_orders_dataset` | Order-level information and order dates/status |
| `olist_order_items_dataset` | Products and sellers associated with orders |
| `olist_customers_dataset` | Customer information and geographic identifiers |
| `olist_products_dataset` | Product information and categories |
| `olist_sellers_dataset` | Seller information and locations |
| `olist_order_payments_dataset` | Payment methods and payment values |
| `olist_order_reviews_dataset` | Customer review information |
| `olist_geolocation_dataset` | Brazilian zip-code geographic information |
| `product_category_name_translation` | Portuguese-to-English product category translation |

---

## 🔧 Technology Stack

### Python
- Pandas
- SQLAlchemy
- Data loading
- Data type conversion
- Date handling
- Data validation

### MySQL
- Database creation
- Table creation
- Relational data storage
- Analytical SQL queries

### SQL
- SELECT
- JOINs
- GROUP BY
- CASE statements
- Aggregate functions
- CTEs
- Window functions
- Date-based analysis
- Business KPI calculations

### Power BI
- Data modeling
- DAX
- Interactive slicers
- Bookmarks
- KPI cards
- Time-series analysis
- Scatter plots
- Pareto analysis
- Maps
- Interactive dashboard design

---

## 🔄 Project Workflow

### 1. Data Import

Python was used to load the OLIST datasets, inspect their structure, check missing values, and convert relevant date columns before loading the data into MySQL.

### 2. Database Setup

MySQL was used to create the database and relational tables for the OLIST datasets.

### 3. SQL Business Analysis

SQL was used to perform business analysis and calculate key metrics across orders, customers, products, sellers, payments, and other dimensions.

### 4. Power BI Data Modeling

The relational data was connected in Power BI and modeled to support interactive filtering and analysis.

### 5. DAX & Dashboard Development

DAX measures were created for KPIs, customer analysis, seller analysis, time-based comparisons, and interactive filtering.

### 6. Dashboard Design

The final Power BI report contains three analytical pages designed for different business perspectives.

---

# 📈 Power BI Dashboard

## 1. Executive Overview

Provides a high-level view of overall business performance.

### Key KPIs

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- YoY performance comparisons

### Key Visuals

- Revenue Trend — YoY Comparison
- Revenue by Customer State
- Top Product Categories
- Payment Type Distribution
- Order Status Distribution

The page includes interactive:

**Year | State | Category**

filters and a Reset Filters control.

---

## 2. Customer Intelligence

Focuses on customer behavior, retention, and purchasing patterns.

### Key KPIs

- Total Customers
- Repeat Customers
- Average Orders per Customer
- Average Customer Spend

### Key Visuals

- Customer Retention Mix
- Customer Order Frequency
- Monthly Customer Acquisition Trend
- Monthly Average Customer Spend

The page allows users to analyze customer behavior dynamically using Year, State, and Category filters.

---

## 3. Seller Performance Intelligence

Analyzes the seller ecosystem and seller-level revenue behavior.

### Key KPIs

- Total Orders
- Items Sold
- Active Sellers
- Average Order Value

### Key Visuals

- Seller Revenue vs Order Volume
- Seller Revenue Concentration
- Monthly Active Sellers

The seller scatter analysis focuses on the top 50 sellers by revenue and uses order volume, revenue, and item volume to identify seller performance patterns.

The Seller Revenue Concentration visual uses a Pareto-style analysis to show the cumulative contribution of the highest-ranked sellers.

---

## 📌 Key Dashboard Insights

### Business Performance

The dashboard reports approximately:

- **R$13.59M Total Revenue**
- **99K Total Orders**
- **95K Total Customers**
- **R$137.75 Average Order Value**

### Customer Behavior

Approximately:

- **95K customers**
- **3K repeat customers**
- **1.03 average orders per customer**
- **R$166.07 average customer spend**

The customer retention analysis shows that the large majority of customers are one-time purchasers, highlighting an opportunity to improve repeat purchasing and customer retention.

### Seller Performance

The seller analysis includes approximately:

- **99K orders**
- **113K items sold**
- **3K active sellers**

The seller revenue concentration analysis shows that the top 50 sellers contribute roughly one-third of total seller revenue, indicating that revenue is distributed across a broad seller base rather than being dominated by only a few sellers.

---

## 📁 Repository Structure

```text
olist-ecommerce-performance/
│
├── data/
│
├── images/
│   ├── executive_overview.png
│   ├── customer_intelligence.png
│   └── seller_performance_intelligence.png
│
├── powerbi/
│   └── OLIST_Ecommerce_Performance.pbix
│
├── python/
│   └── import_data.py
│
├── sql/
│   ├── 01_database_setup.sql
│   ├── 02_create_tables.sql
│   └── 03_business_analysis.sql
│
├── .gitignore
└── README.md