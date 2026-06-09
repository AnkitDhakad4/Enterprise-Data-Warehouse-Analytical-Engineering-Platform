# Enterprise Data Warehouse & Analytical Engineering Platform
An end-to-end modern data warehousing solution executing raw ERP and CRM dataset ingestion, data cleansing, and multi-layered dimensional modeling utilizing the Medallion Architecture.

---

## 🏗️ Data Architecture

The ingestion and transformation framework strictly follows the **Medallion Architecture**, implementing modular physical segregation across Bronze, Silver, and Gold relational layers:

1. **Bronze Layer**: Acts as the initial Operational Data Store (ODS). Raw transactional files from source ERP and CRM infrastructures are extracted and loaded into schema-matched storage tables.
2. **Silver Layer**: Executes data cleaning, text formatting standardization, logical imputation, and target entity deduplication. 
3. **Gold Layer**: Aggregates enterprise data into a highly performant star schema consisting of decoupled Fact and Dimension tables optimized for analytical query execution.

---

## 📖 System Engineering & Project Scope

This project translates real-world business transaction silos into a structured analytics platform by implementing:

* **Data Engineering**: Architecting local relational environments from scratch using structured Data Definition Language (DDL) and constraint setups.
* **ETL Pipelines**: Writing modular scripts that reliably execute cross-layer ingestion workflows.
* **Data Modeling**: Transforming operational tables into clean relational tables utilizing standard primary and foreign key mapping definitions.
* **Analytical Reporting**: Executing advanced analytical SQL queries to evaluate critical performance metrics across different business pillars.

---

## 🚀 Engineering Requirements & Technical Specifications

### 1. Data Warehousing & Architecture
* **Data Sources**: Ingest isolated, structured operational data from two distinct legacy core system components: an Enterprise Resource Planning (ERP) engine and a Customer Relationship Management (CRM) application.
* **Data Quality Constraints**: Handle missing field metadata, data anomalies, and inconsistencies before publishing to the reporting engine.
* **Integration Logic**: Consolidate disparate transactional objects into a singular unified schema model.

### 2. Analytical Business Intelligence
The analytical layer leverages advanced SQL mechanics—including **Common Table Expressions (CTEs)** and **Window Functions** (`RANK()`, `ROW_NUMBER()`, `SUM() OVER()`)—to isolate and evaluate:
* **Customer Behavior**: Month-over-month order frequency, retention indicators, and cohort behavior.
* **Product Performance**: Total sales metrics, volume ranking velocities, and fast-moving category segments.
* **Sales Trends**: Operational revenue fluctuations, average cart values, and chronological growth markers.

---

## 📂 Repository Structure


---

## 🛠️ Technical Stack Utilized
* **Database Engine:** Microsoft SQL Server Express
* **Database Administration Interface:** SQL Server Management Studio (SSMS)
* **Architecture Diagram Tool:** Draw.io
* **Version Control Environment:** Git / GitHub

---

## 👨‍💻 Developed By
* **GitHub:** [Ankit Dhakad](https://github.com/ankitdhakad4)
* **Professional Network:** [LinkedIn](https://www.linkedin.com/in/ankitdhakad4/)

---
*Disclaimer: This repository serves as a standalone engineering case study demonstrating database design, analytical querying mechanics, and structured pipeline orchestration.*