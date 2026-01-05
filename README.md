# End-to-End BI Solution: Sales Data Warehouse (Comptoir Project)

## 📌 Project Overview
This project demonstrates the design and implementation of a complete Business Intelligence (BI) solution, from building a Star Schema to ETL processing and Data Mining.

## 🛠 Tech Stack
* **ETL Tool:** Talend Open Studio for Data Integration
* **Database:** Microsoft SQL Server (SSMS)
* **Data Mining:** WEKA (Apriori & J48 algorithms)
* **Design:** Star Schema (Fact & Dimension tables)

## 🚀 Key Features
- **Data Modeling:** Designed a Star Schema for sales data (Fact_Vente, Dim_Client, Dim_Article, Dim_Temps).
- **ETL Pipelines:** Developed jobs in Talend to extract data from various sources, transform them (handling types, nulls, and sequences), and load them into the Data Warehouse.
- **Data Mining:** Analyzed customer buying patterns using Association Rules (Apriori) in WEKA to provide business recommendations.

## 📁 Repository Structure
- `/Talend_Jobs`: Exported Talend job files.
- `/SQL_Scripts`: Table creation and schema definitions.
- `/Data_Mining`: WEKA association rules results.
