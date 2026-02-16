#  SQL & BI Testing Project

## 📌 Project Overview

This repository demonstrates a complete **SQL + Business Intelligence
(BI)** workflow using a structured sales dataset.\
It includes raw data files, SQL analysis scripts, and a Power BI
dashboard for visualization.

The project simulates a real-world **Data Analytics / BI testing
scenario** where data is validated, analyzed, and transformed into
meaningful business insights.

------------------------------------------------------------------------

##  Repository Structure

| File Name \| Description \|

\|-----------\|-------------\| FactInternetSales.csv \| Fact table
containing internet sales transactions \| \| SalesBudget.xlsx \| Budget
data used for comparison with actual sales \| \|
data_table-DimCustomer.csv \| Customer dimension table \| \|
data_table-DimDate.csv \| Date dimension table \| \|
data_table-DimProduct.csv \| Product dimension table \| \|
project-analysis.sql \| SQL queries for analysis and reporting \| \|
project-visualization_powerbi.pbix \| Power BI dashboard file \|

------------------------------------------------------------------------

##  Data Model

This project follows a **Star Schema** structure:

-   **Fact Table**
    -   FactInternetSales
-   **Dimension Tables**
    -   DimCustomer
    -   DimDate
    -   DimProduct

This structure is commonly used in **Data Warehousing and BI systems**.

------------------------------------------------------------------------

##  SQL Analysis

The `project-analysis.sql` file contains queries for:

-   Sales aggregation (daily, monthly, yearly)
-   Revenue analysis
-   Customer segmentation insights
-   Product performance analysis
-   Budget vs Actual comparison

These queries simulate real BI reporting and validation scenarios.

------------------------------------------------------------------------

##  Power BI Dashboard

The `.pbix` file includes:

-   Sales overview dashboard
-   Time-based trend analysis
-   Product-wise performance visuals
-   Budget vs Actual comparison charts
-   KPI indicators

You can open the file using **Microsoft Power BI Desktop**.

------------------------------------------------------------------------

##  How to Use

### Step 1: Import Data into SQL

-   Create tables based on the CSV structure.
-   Import CSV files into your SQL database (MySQL / PostgreSQL / SQL
    Server).

### Step 2: Run SQL Script

-   Execute `project-analysis.sql` to generate analytical outputs.

### Step 3: Open Power BI File

-   Open `project-visualization_powerbi.pbix` in Power BI Desktop.
-   Refresh data source connections if needed.

------------------------------------------------------------------------

##  Skills Demonstrated

-   SQL Query Writing
-   Data Cleaning & Transformation
-   Star Schema Modeling
-   Business Intelligence Reporting
-   Data Visualization (Power BI)
-   Analytical Thinking

------------------------------------------------------------------------

##  Project Purpose

This project is ideal for:

-   Practicing SQL queries for BI roles
-   Demonstrating BI portfolio projects
-   Learning data warehouse schema concepts
-   Interview preparation for Data Analyst / BI Developer roles

------------------------------------------------------------------------
