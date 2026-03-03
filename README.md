# IPL Data Analytics with Apache Spark & Databricks

An end-to-end batch data pipeline designed to ingest, process, and analyze Indian Premier League (IPL) cricket data. This project leverages **AWS S3**, **Databricks**, and **PySpark** to transform raw datasets into actionable insights through distributed computing and advanced SQL analytics.

## 🏗️ Architecture
1.  **Ingestion**: Raw IPL datasets are stored and retrieved from **AWS S3** buckets.
2.  **Processing**: Data is loaded into **Databricks** where **PySpark** is used for distributed cleaning and transformation.
3.  **Transformation**: Implementation of **Spark SQL** and **Window Functions** for complex aggregations (e.g., player performance trends, team standings).
4.  **Data Quality**: Schema validation and data typing ensure consistency for downstream reporting.
5.  **Visualization**: Final insights are visualized using **Seaborn** and **Matplotlib** to identify key trends.

## 🛠️ Tech Stack
- **Language:** Python (PySpark)
- **Data Processing:** Apache Spark, Spark SQL
- **Cloud Infrastructure:** AWS S3 (Storage), Databricks (Unified Analytics Platform)
- **Data Visualization:** Seaborn, Matplotlib
- **Notebook Environment:** Jupyter / Databricks Notebooks

## 📊 Key Features & Analytics
- **Distributed ETL:** Efficiently handles large-scale datasets using Spark DataFrames.
- **Advanced SQL:** Utilizes Window functions for ranking players and calculating running totals.
- **Schema Management:** Strict schema enforcement to prevent data drift and ensure pipeline reliability.
- **Business Insights:** - Top performing players based on strike rates and averages.
    - Team win/loss analysis across different venues.
    - Impact of toss decisions on match outcomes.

## 🚀 Getting Started

### Prerequisites
- A **Databricks** account (Community or Enterprise).
- An **AWS Account** with an S3 bucket containing the IPL dataset.
- Access to this **GitHub** repository linked to your Databricks Workspace.

### Setup
1.  **Clone the Repo**: 
    ```bash
    git clone [https://github.com/Sagar387/IPL_data_analytics.git](https://github.com/Sagar387/IPL_data_analytics.git)
    ```
2.  **Import to Databricks**: Link this repository to your Databricks workspace using the **Repos** feature.
3.  **Configure AWS Credentials**: Set up your S3 mount point or use `spark.conf.set()` to provide your AWS Access/Secret keys securely.
4.  **Run the Notebook**: Execute `ipl-analysis.ipynb` to trigger the pipeline.

## 📁 Project Structure
- `ipl-analysis.ipynb`: The primary Databricks notebook containing the ETL and Analysis logic.
- `README.md`: Project documentation.

---
**Specialization:** Data Science & Data Engineering
