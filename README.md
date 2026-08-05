# End-to-End Azure Data Engineering & E-Commerce Lakehouse Pipeline

An end-to-end cloud data engineering pipeline built on Microsoft Azure using the Medallion Architecture (Bronze -> Silver -> Gold). This project ingests raw transactional data via REST APIs using Azure Data Factory (ADF), processes and cleanses it using Azure Databricks (PySpark), and models the final Gold layer for interactive business intelligence in Tableau.

---

## Executive Summary & Architecture Adaptation

* Objective: Build a scalable, automated pipeline to ingest multi-table e-commerce data (Fact_Sales, Fact_Returns, Dim_Customer, Dim_Product, Dim_Territory, Dim_Calendar), perform schema validation and transformation, and serve business metrics to stakeholders.
* Architecture Strategy: Inspired by Ansh Lamba's data engineering framework.
* Cost & Infrastructure Optimization:
  Note: In enterprise setups, Azure Synapse Analytics or Azure SQL Database is often used as the Gold serving layer. To navigate subscription constraints and avoid high compute costs associated with Synapse in a personal environment, the Gold layer was optimized directly within ADLS Gen2 storage using Delta/Curated CSV formats and seamlessly connected to Tableau Desktop via a Star Schema data model.

---

## End-to-End Pipeline Architecture

[ HTTP REST API / GitHub ]
       │
       ▼ (Azure Data Factory - Linked Services & Dynamic Copy Pipelines)
┌─────────────────────────────────────────────────────────────────┐
│                    Azure Data Lake Storage Gen2                 │
│                                                                 │
│   ┌──────────────────┐    ┌──────────────────┐    ┌───────────┐ │
│   │  Bronze Layer    │ ─► │   Silver Layer   │ ─► │Gold Layer │ │
│   │  (Raw Ingestion) │    │  (Cleansed/Joined│    │(Aggregated│ │
│   └──────────────────┘    └──────────────────┘    └───────────┘ │
└─────────────────────────────────────────────────────────────────┘
                               │ (PySpark Transformations)
                               ▼
                   [ Azure Databricks Cluster ]
                               │
                               ▼
                       [ Tableau Desktop ]
                     (Star Schema Reporting)

---

## Tech Stack & Services Used

* Orchestration: Azure Data Factory (ADF) - Dynamic, parameterized pipelines and linked services for API data ingestion.
* Data Lake Storage: ADLS Gen2 - Hierarchical namespace storage across Bronze, Silver, and Gold containers.
* Data Processing: Azure Databricks / PySpark - Data cleansing, schema enforcement, null handling, and star schema transformations.
* Data Modeling & BI: Tableau Desktop - Star schema relationship modeling, DAX metrics, and interactive executive reporting.

---

## Repository Structure

End-to-End-Azure-Data-Engineering-Project/
│
├── README.md                           <-- Project Overview & Documentation
├── .gitignore                          <-- Excludes Sensitive Credentials & Cache
├── requirements.txt                    <-- Python/PySpark Dependencies
│
├── adf/                                <-- ADF Pipeline JSON Definitions
│   ├── linked_services/                <-- HTTP & ADLS Gen2 Service Connections
│   └── pipelines/                      <-- Dynamic Copy Data Ingestion Pipelines
│
├── data/                               <-- Sample Datasets
│   ├── raw/                            <-- Truncated Raw CSVs (Bronze inputs)
│   └── curated/                        <-- Processed Star Schema Data (Gold outputs)
│
├── notebooks/                          <-- Databricks PySpark Notebooks
│   ├── 01_bronze_to_silver.ipynb       <-- Data Cleansing & Type Casting
│   ├── 02_silver_to_gold.ipynb         <-- Aggregations & Star Schema Construction
│   └── 03_data_quality_validation.ipynb<-- Referential Integrity & Null Audits
│
├── Tableau/                            <-- Tableau Reports & Visuals
│   ├── AdventureWorks_Executive.pbix   <-- Tableau Report File
│   └── dashboard_preview.png           <-- Dashboard Screenshot
│
└── docs/                               <-- Diagrams & Schemas
    ├── architecture_diagram.png        <-- Pipeline Flow Chart
    └── star_schema_model.png           <-- Tableau Data Model View

---

## Key Pipeline Stages

### 1. Ingestion (Bronze Layer)
* Configured ADF Linked Services to pull raw datasets dynamically from HTTP source endpoints.
* Stored raw files in ADLS Gen2 Bronze container without modification to preserve historical lineage.

### 2. Transformation (Silver Layer)
* Mounted ADLS Gen2 containers directly inside Azure Databricks.
* Standardized date fields, fixed column data types, removed duplicates, and handled missing values using PySpark DataFrames.

### 3. Analytics & Gold Serving Layer
* Aggregated sales metrics, calculated order volumes, and built optimized dimension tables.
* Exported Gold layer data and imported it into Tableau Desktop, establishing a Star Schema:
  * Fact_Sales and Fact_Returns linked via primary keys (CustomerKey, ProductKey, TerritoryKey, Date).

---

## Business Intelligence & Key Insights

![Tableau Dashboard](powerbi/dashboard_preview.png)

Key Business Insights Delivered:
1. Sales Acceleration: Identified an inflection point where monthly order volume surged significantly, expanding from early baseline levels to over 8,000+ units per month.
2. Regional Revenue Breakdown: The United States (~30,000 units) and Australia (~18,000 units) represent the top revenue-generating territories.
3. Product Performance: High-frequency accessories (Tires & Tubes, Bottles & Cages) drive order volume, whereas core categories (Road Bikes, Mountain Bikes) drive overall profit margin.
4. Return Rate Discrepancies: High-ticket items like Mountain Bikes experienced elevated return rates, signaling potential sizing or quality control issues for operational review.

---

## How to Reproduce

1. Clone the Repo:
   git clone https://github.com/misingh27/End-to-End-Azure-Data-Engineering-Project.git

2. Azure Configuration:
   * Create an ADLS Gen2 Storage Account with three containers: bronze, silver, and gold.
   * Set up Azure Data Factory and import pipeline templates from the /adf/ directory.

3. Databricks Notebooks:
   * Import notebooks from /notebooks/ into your Databricks Workspace.
   * Run 01_bronze_to_silver.ipynb followed by 02_silver_to_gold.ipynb.

4. Tableau Reporting:
   * Open /powerbi/AdventureWorks_Executive.pbix in Tableau Desktop and update the file/source path to point to your Gold directory.
