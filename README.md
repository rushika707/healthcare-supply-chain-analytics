# Healthcare Supply Chain & Inventory Analytics Dashboard

## Project Overview

This project focuses on analyzing healthcare supply chain and inventory operations using Python, SQL, and Power BI. The objective of the project is to optimize inventory management, improve supplier performance analysis, monitor logistics efficiency, and generate data-driven business insights for operational decision-making.

The project simulates a real-world healthcare and pharmacy supply chain environment where products, suppliers, transportation modes, manufacturing costs, and inventory metrics are analyzed through interactive dashboards and KPI-based analytics.

The dashboard helps stakeholders identify:

* High-performing suppliers
* Revenue-generating product categories
* Transportation cost distribution
* Inventory turnover efficiency
* Operational bottlenecks
* Manufacturing and logistics performance

---

# Business Problem

Healthcare and pharmacy delivery companies require efficient inventory and supply chain management to ensure medicine availability, reduce operational costs, and optimize supplier performance.

The challenge is to analyze supplier efficiency, inventory turnover, transportation costs, product profitability, and operational performance using data analytics tools.

This project addresses these challenges by building an end-to-end analytics solution using Python, SQL, and Power BI.

---

# Objectives

* Analyze healthcare supply chain operations
* Monitor supplier profitability and efficiency
* Identify high-revenue product categories
* Evaluate transportation and logistics costs
* Measure inventory turnover performance
* Build interactive dashboards for business insights
* Perform data preprocessing and KPI engineering

---

# Tools & Technologies Used

| Tool       | Purpose                                 |
| ---------- | --------------------------------------- |
| Python     | Data preprocessing and KPI engineering  |
| Pandas     | Data manipulation and cleaning          |
| SQLite     | Database creation and SQL analysis      |
| SQL        | Data querying and analysis              |
| Power BI   | Dashboard development and visualization |
| Matplotlib | Data visualization                      |
| Seaborn    | Exploratory data analysis               |

---

# Dataset Information

The dataset used in this project contains healthcare supply chain operational data including:

* Product categories
* Supplier information
* Revenue generated
* Inventory levels
* Transportation modes
* Manufacturing costs
* Defect rates
* Lead times
* Shipping routes
* Logistics costs

Dataset Source:

* Kaggle Supply Chain Dataset

---

# Data Preprocessing

The following preprocessing steps were performed using Python:

* Removed duplicate records
* Handled missing values
* Fixed datatype inconsistencies
* Converted numerical columns properly
* Created analytical KPI columns
* Exported cleaned dataset for Power BI

---

# KPI Engineering

The following KPIs were engineered during analysis:

## Gross Profit

```python
Gross Profit = Revenue generated - Manufacturing costs
```

Measures profitability generated from products.

---

## Inventory Turnover

```python
Inventory Turnover = Number of products sold / Stock levels
```

Measures how efficiently inventory moves.

---

## Supply Chain Efficiency

```python
Supply Chain Efficiency = Revenue generated / Costs
```

Measures operational efficiency of the supply chain.

---

## Defect Impact

```python
Defect Impact = Defect rates * Manufacturing costs
```

Measures the financial impact of defective products.

---

# SQL Analysis

SQL was used for:

* Querying operational data
* Creating analytical summaries
* Performing KPI-based analysis
* Exploring supplier and product performance

Example SQL Query:

```sql
SELECT Product_type,
       SUM(Revenue_generated) AS Total_Revenue
FROM supply_chain
GROUP BY Product_type
ORDER BY Total_Revenue DESC;
```

---

# Exploratory Data Analysis (EDA)

EDA was performed using Python libraries such as Matplotlib and Seaborn.

The following analyses were conducted:

* Revenue distribution
* Supplier profitability analysis
* Inventory turnover distribution
* Transportation cost analysis
* Correlation heatmaps
* Operational performance insights

---

# Power BI Dashboard Features

The project dashboard contains multiple analytical pages.

## Page 1 — Executive Overview

Features:

* Total Revenue KPI
* Total Profit KPI
* Inventory Turnover KPI
* Supply Chain Efficiency KPI
* Revenue by Product Type
* Transportation Cost Distribution
* Top Suppliers by Profit
* Interactive slicers

---

## Page 2 — Operational Insights

Features:

* Defect Rate vs Profitability
* Lead Time Analysis
* Manufacturing Cost Analysis
* Logistics performance insights
* Operational efficiency analysis

---

# Business Insights

The following business insights were identified:

* Skincare products generate the highest revenue.
* Road transportation contributes the highest logistics costs.
* Supplier profitability varies significantly across suppliers.
* Higher defect rates negatively affect profitability.
* Certain transportation routes have higher lead times.
* Inventory turnover indicates fast-moving product categories.

---

# Dashboard Benefits

The dashboard enables:

* Faster operational decision-making
* Inventory optimization
* Supplier performance monitoring
* Logistics cost analysis
* Business intelligence reporting
* Interactive analytical exploration

---

# Challenges Faced

During development, several real-world data challenges were encountered:

* Datatype inconsistencies in Power BI
* Numerical conversion errors
* Missing and invalid values
* KPI preprocessing challenges
* Dashboard formatting and layout optimization

These issues were resolved using Python preprocessing and Power Query transformations.

---

# Learning Outcomes

Through this project, the following skills were developed:

* Data preprocessing using Python
* SQL querying and analysis
* KPI engineering
* Supply chain analytics
* Healthcare operations analysis
* Power BI dashboard development
* Data visualization techniques
* Business insight generation

---

# Future Improvements

Future enhancements can include:

* Demand forecasting using Machine Learning
* Predictive inventory analytics
* Real-time dashboard integration
* Automated ETL pipelines
* Cloud deployment using AWS
* Advanced DAX calculations

---

# Conclusion

This project successfully demonstrates the use of Python, SQL, and Power BI to analyze healthcare supply chain and inventory operations.

The dashboard provides valuable operational insights into supplier performance, inventory turnover, logistics costs, and product profitability, enabling data-driven business decision-making.

The project reflects practical real-world analytics workflows commonly used in healthcare, logistics, and supply chain industries.

---

# Author

Rushika Sree

