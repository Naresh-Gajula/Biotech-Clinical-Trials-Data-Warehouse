# Biotech Clinical Trials Data Warehouse

## 📌 Project Overview
This project involves building a centralized **Data Warehouse (DW)** to manage and analyze large volumes of clinical trial data. The system tracks clinical studies, sites, patients, and sponsors, enabling stakeholders to monitor trial efficiency and compliance.

The architecture follows a multi-layer approach (Staging → ODS → Data Warehouse) implemented on **Snowflake**, with **Talend** serving as the ETL backbone to orchestrate data movement and transformation.

## 🏗 Architecture & Methodology
The data pipeline utilizes **Talend** to move data through three critical layers:


<img width="1247" height="705" alt="image" src="https://github.com/user-attachments/assets/280f7da6-fc12-4c12-88d0-edf1d9310606" />



### 1. Staging Layer (Raw Data)
* **Ingestion:** Used **Talend** jobs to ingest raw flat files (CSV/JSON) for `Clinical_Trial_Studies`, `Sites`, `Sponsors`, and `Patients` into Snowflake staging tables.
* **Validation:** Performed initial data type checks and formatting within Talend before loading.

### 2. ODS Layer (Operational Data Store)
* **Transformation:** Developed **Talend** mappings to normalize data into **3NF (Third Normal Form)**, eliminating redundancy.
* **Loading:** Populated operational tables like `ODS_Studies`, `ODS_Sites`, and `ODS_Patients`.

### 3. Data Warehouse Layer (Dimensional Modeling)
* **Modeling:** Designed a **Star Schema** optimized for analytics.
* **Fact Table:** `Fact_Clinical_Trials` (Aggregated metrics like enrollment counts and study durations).
* **Dimension Tables:** `Dim_Date`, `Dim_Study`, `Dim_Site`, `Dim_Patient`.

## 📈 Dashboard & Reporting
<img width="1308" height="552" alt="image" src="https://github.com/user-attachments/assets/bc0375df-815d-44fd-8831-abe7497802dd" />


The final data warehouse powers an interactive dashboard built in PowerBI that tracks key clinical metrics:
* **Study Progress:** Visualizing the number of "Active" vs. "Completed" studies by Phase (I-IV).
* **Patient Enrollment:** Tracking actual patient recruitment numbers against target goals per site.
* **Site Performance:** Identifying top-performing clinical sites based on enrollment speed and data quality.
* **Geographic Distribution:** Map view of clinical sites and patient density across regions.

## 🛠 Tech Stack
* **ETL Tool:** Talend (Data Integration & Transformation)
* **Database:** Snowflake (Cloud Data Platform)
* **Visualization:**  PowerBI
* **Language:** SQL (DDL, DML)
* **Modeling:** Star Schema, Dimensional Modeling

## 📊 Key Data Entities
* **Studies:** Tracking ID, Title, Status, and Phase.
* **Sites:** Location data, Investigator Name, and Site Status.
* **Patients:** Demographics, Enrollment Dates, and Completion Status.
* **Sponsors:** Funding sources and industry partners.

## 🚀 Key Features
* **Automated ETL Pipelines:** Built reusable **Talend** workflows to handle large-scale data ingestion.
* **Data Quality:** Implemented validation rules within Talend to ensure only clean data reaches the ODS layer.
* **Scalable Architecture:** Leveraged Snowflake's compute power combined with Talend's orchestration for high-performance data processing.
