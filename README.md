# 🚕 Egyptian Taxi Platform - Azure Serverless SQL Lakehouse

An end-to-end, serverless data engineering solution built on **Microsoft Azure** to ingest, transform, and analyze ride-hailing and taxi trip data across Egypt (Cairo, Giza, Alexandria, etc.) using a cost-effective **Lakehouse architecture**.

## 📌 Project Overview
This project addresses the challenge of processing high-volume transportation data without maintaining expensive, always-on compute clusters. By leveraging **Azure Synapse Serverless SQL Pools** on top of **Azure Data Lake Storage Gen2 (ADLS)**, the solution implements a scalable **Medallion Architecture** to deliver actionable insights on trip demand, fare revenue in EGP, traffic impact, and driver performance.

## 🏗️ Azure Architecture & Data Flow
The data pipeline follows the **Medallion Architecture** across dedicated containers/folders in ADLS Gen2:

1. **🥉 Bronze Layer (Raw Ingestion):** 
   * Raw trip logs, driver profiles, and payment records (CSV/JSON) are ingested into ADLS Gen2 via **Azure Data Factory / Synapse Pipelines**.
   * Queried directly in-place using `OPENROWSET` without data movement.
2. **🥈 Silver Layer (Cleansed & Standardized):** 
   * Data cleansing, deduplication.
   * Transformed and stored as compressed **Parquet** files using **CETAS (Create External Table As Select)**.
3. **🥇 Gold Layer (Business-Ready Star Schema / Views):** 
   * Materialized Star-schema external tables (`fact_trips`, `dim_driver`, `dim_vehicle`, `dim_vendor`, `dim_zone`, `dim_date`, `dim_hour`, `dim_trip_status`, `dim_payment`) stored as optimized **Parquet** files via **CETAS** to minimize query latency and Synapse data-processed costs.
   * Exposed through a clean semantic layer of **SQL Views** for seamless, secure Power BI consumption.


## 🛠️ Azure Tech Stack
* **Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
* **Compute & Query Engine:** Azure Synapse Analytics (Serverless SQL Pool)
* **Data Integration / ETL:** Azure Data Factory (ADF) / Synapse Analytics
* **File Formats:** CSV / JSON (Bronze) ➡️ Parquet (Silver) ➡️ Optimized Parquet Tables via CETAS + SQL Views (Gold).
* **BI & Visualization:** Microsoft Power BI (connected via Synapse SQL Endpoint)

## 📊 Power BI Dashboard & Analytical Insights

The Taxi Insights dashboard consists of three interactive pages designed to transform taxi trip data into actionable business insights.

### 1. Executive Overview
- Monitoring key business KPIs: total bookings, gross trip value, completion rate, and cancellation rate.
- Tracking trip performance and monthly financial trends.
- Analyzing trip status distribution and service quality.
- Comparing vendor performance based on gross trip value and commission revenue.

### 2. Demand & Pricing Analytics
- Identifying peak demand hours and hourly trip patterns.
- Analyzing geographic demand distribution across Egyptian cities.
- Evaluating the relationship between surge pricing, average fare, and average commission per booking.
- Examining completed trip distribution by driver gender.

### 3. Payments & Top Performers
- Analyzing payment method distribution across cash, card, and digital wallet transactions.
- Monitoring total commission revenue and gross trip value.
- Identifying the top 10 drivers by commission revenue.
- Ranking the top 5 vehicle brands by completed trip value.
- Highlighting top-performing drivers and vehicle brands through detailed performance profiles.

### 🔍 Interactive Analysis
The dashboard provides dynamic filtering by year, month, day, and payment method where applicable, enabling users to explore business performance across different time periods and analytical dimensions.

## 📂 Folder Structure
```text
├── data/            
│   ├── README.md               # Sample raw data files (trips_000, drivers, zones, vehicles, vendors)
└── README.md                   # Project Overview
├── architecture.png            # Azure End-to-End Architecture Diagram
├── config.json/                # JSON definitions for ADF/Synapse Pipelines
├── powerbi/                    # Power BI Report (.pbix) & dashboard screenshots
```
