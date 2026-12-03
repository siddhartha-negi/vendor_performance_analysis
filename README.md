# 📊 Vendor Performance Analysis

An end-to-end Data Analytics project focused on analyzing vendor performance, sales, purchasing patterns, profitability, and inventory efficiency using **Python, SQL, and Power BI**.

## 📌 Overview

This project analyzes vendor and product-level data to understand purchasing and sales performance, evaluate profitability, and identify opportunities for better inventory and vendor management.

The project follows a complete data analytics workflow, including data ingestion, SQL-based data aggregation, data cleaning, Exploratory Data Analysis (EDA), and Power BI dashboard development.

### Project Objectives

- Analyze vendor-wise and brand-wise sales performance.
- Evaluate purchasing costs and sales revenue.
- Calculate profitability and profit margins.
- Understand inventory turnover and unsold inventory.
- Support data-driven vendor selection and pricing decisions.

## 📂 Dataset

The project uses vendor, purchase, sales, inventory, purchase price, and freight-related data.

The analysis includes information such as:

- Vendor details and product brands.
- Purchase quantities and purchase costs.
- Sales quantities and sales revenue.
- Product prices and volume.
- Freight costs and excise tax.
- Inventory levels and stock movement.

**Analysis Dataset:** `vendor_sales_summary.csv`

**Note:** The original raw datasets and generated SQLite database are excluded from this repository due to their large file sizes. The database can be recreated locally using the provided Python ingestion script. Sample data may be included for demonstration and exploration.**Note:** The original raw datasets and generated SQLite database are excluded from this repository due to their large file sizes. The database can be recreated locally using the provided Python ingestion script. Sample data may be included for demonstration and exploration.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| SQLite | Database management |
| SQL | Data aggregation and analysis |
| Power BI | Interactive dashboard development |
| Jupyter Notebook | Analysis and documentation |

## 🔄 Project Workflow

### 1. Data Ingestion – Python

- Loaded multiple CSV files into a SQLite database.
- Used Python scripts to automate data ingestion.
- Organized raw data into database tables for further analysis.

### 2. Data Exploration & SQL Analysis

- Explored database tables and their relationships.
- Used SQL queries and Common Table Expressions (CTEs) to combine purchase, sales, and freight data.
- Aggregated vendor and brand-level information.
- Created a consolidated vendor sales summary.

### 3. Data Cleaning & Feature Engineering

- Handled missing values.
- Standardized data types and categorical values.
- Calculated important business metrics, including:
  - Gross Profit
  - Profit Margin
  - Stock Turnover
  - Sales-to-Purchase Ratio
- Prepared the summarized dataset for analysis and visualization.

### 4. Exploratory Data Analysis (EDA)

- Analyzed vendor and brand-level performance.
- Examined sales, purchasing, and profitability patterns.
- Explored inventory efficiency and product performance.
- Used charts and statistical analysis to identify trends and potential business opportunities.

### 5. Power BI Dashboard

- Developed an interactive dashboard to visualize vendor performance.
- Presented key sales, purchase, and profitability metrics.
- Enabled comparison of vendor and product performance.
- Communicated analytical findings through visual reports.

## 📊 Dashboard Preview

The Power BI dashboard provides a visual overview of vendor performance, sales, purchasing, and profitability metrics.

<img width="1342" height="755" alt="Screenshot 2026-12-02 230221" src="https://github.com/user-attachments/assets/fcd8c183-06f4-460e-a679-304e75613ab0" />

**Power BI File:** `Vendor Performance Dashboard.pbix`

## 📈 Key Analysis Areas

- **Vendor Performance:** Comparison of vendors based on sales and purchase value.
- **Profitability Analysis:** Evaluation of gross profit and profit margins.
- **Brand Analysis:** Identification of product brands contributing to sales and profit.
- **Inventory Analysis:** Assessment of stock turnover and unsold inventory.
- **Purchase Analysis:** Analysis of purchasing quantities, costs, and order sizes.
- **Pricing Analysis:** Exploration of purchase prices and sales performance.

## 🎯 Skills Demonstrated

- Data Ingestion & Processing
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Python for Data Analytics
- SQL Querying & Data Aggregation
- Database Management using SQLite
- Feature Engineering
- Statistical Analysis
- Data Visualization
- Power BI Dashboard Development
- Business Intelligence
- Analytical Thinking & Problem Solving
