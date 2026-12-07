# azure-retail-data-engineering
End-to-end Azure Data Engineering project using Azure Data Factory, ADLS Gen2, Azure Databricks, PySpark and Delta Lake.

# Project-overview
Developed an end-to-end Banking Transaction & Fraud Analytics Platform using Azure Data Factory, ADLS Gen2, Azure Databricks, PySpark and Delta Lake to ingest, process and transform banking data using Medallion Architecture.

Implemented incremental data loading, data quality checks and rule-based fraud detection to identify potentially suspicious transactions and generate actionable business insights.

# Business Problem
Banks process large volumes of financial transactions across multiple channels, making it challenging to efficiently monitor transaction activities, maintain data accuracy, and identify potentially fraudulent patterns. The lack of a centralized and automated data processing system limits timely fraud detection and business insights. The bank requires a scalable data engineering solution to consolidate transaction data, identify suspicious activities, maintain data quality, and provide reliable analytics for better financial monitoring and decision-making.

# Technology Stack
Cloud Platform: Microsoft Azure

Data Ingestion: Azure Data Factory (ADF)

Data Storage: Azure Data Lake Storage Gen2 (ADLS)

Data Processing: Azure Databricks

Programming Languages: Python, PySpark, SQL

Data Storage Format: Delta Lake

Architecture: Medallion Architecture (Bronze, Silver, Gold)

Database: Azure SQL Database

Visualization: Power BI

Version Control: Git, GitHub

Monitoring: Azure Monitor

# Architecture
The project follows the Medallion Architecture:

Bronze Layer – Raw data ingestion

Silver Layer – Data cleansing and transformation

Gold Layer – Business-ready analytical datasets

# Planned Features

Automated data ingestion using Azure Data Factory.

Incremental data loading from multiple banking data sources.

Bronze, Silver, and Gold layer implementation using Medallion Architecture.

Data cleansing, validation, and duplicate record handling using PySpark.

SCD Type 2 implementation to maintain historical customer records.

Rule-based fraud detection for high-value, repeated, and unusual-location transactions.

Data quality checks and source-to-target reconciliation.

Delta Lake optimization for improved query performance.

Pipeline monitoring, logging, and error handling.

Interactive Power BI dashboards for transaction and fraud analytics.

# Project Status

Currently in development

# Learning Objectives

Build practical Azure Data Engineering skills through a business-oriented, end-to-end implementation.

