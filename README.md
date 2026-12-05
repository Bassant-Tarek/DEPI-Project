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
   * Data cleansing, deduplication, timestamp standardization (`Africa/Cairo`), and spatial filtering for Egyptian governorates/zones.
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

## 📊 Key Analytical Use Cases
* **Demand & Surge Hotspots:** Identifying peak hours and high-traffic zones (e.g., Nasr City, Maadi, Heliopolis, 6th of October).
* **Financial & Payment Metrics:** Tracking gross revenue (EGP), surge pricing impact, and Cash vs. Digital Wallet/Card adoption.
* **Operational Efficiency:** Measuring trip duration, average distance (km), wait times, and cancellation rates.

## 📂 Folder Structure
```text
├── data/            
│   ├── README.md               # Sample raw data files (trips_000, drivers, zones, vehicles, vendors)
└── README.md                   # Project Overview
├── architecture.png            # Azure End-to-End Architecture Diagram
├── config.json/                # JSON definitions for ADF/Synapse Pipelines
├── powerbi/                    # Power BI Report (.pbix) & dashboard screenshots
```
