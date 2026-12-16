# Metadata Driven Azure Lakehouse Pipeline

An end-to-end Medallion Architecture (Bronze → Silver → Gold) data engineering project built on Microsoft Azure. This pipeline automates incremental data ingestion from Azure SQL Database, executes serverless stream processing and transformations in Azure Databricks, and maintains Slowly Changing Dimension (SCD Type 2) history using Databricks Lakeflow Declarative Pipelines (DLT) under Unity Catalog governance.

## Tech Stack
* **Languages:** Python, SQL
* **Ingestion & Orchestration:** Azure Data Factory (ADF), Databricks Workflows (Jobs)
* **Storage & Governance:** Azure Data Lake Storage (ADLS) Gen2, Databricks Unity Catalog
* **Compute & Processing:** Databricks Serverless Compute, PySpark Structured Streaming
* **Data Modeling:** Databricks Lakeflow Declarative Pipelines / DLT (create_auto_cdc_flow for SCD Type 2)

## ADF Pipeline
<p align="center"/>
<img width="668" height="184" alt="ADF_pipeline"  src="https://github.com/user-attachments/assets/faaf5e3f-0b53-4a1c-a29d-49646ad47c11" />
</p>
<br>

- [x] Ingestion is driven by a dynamic JSON array parameter iterated via an ADF ForEach loop. This supports watermark-based incremental CDC loads as well as on-demand historical backfills (from_date) without modifying pipeline code.

- [x] Deployed Silver-layer transformations using PySpark Structured Streaming (readStream / writeStream) on Databricks
Serverless Compute with hourly scheduled execution.

- [x] Automated SCD Type 2 Modeling (Gold Layer) with Databricks Lakeflow Declarative Pipelines (DLT) using create_auto_cdc_flow (stored_as_scd_type=2) to automatically track historical attribute changes across dimension tables using __START_AT and __END_AT effective timestamps.

<p align="center"/>
<img width="632" height="323" alt="gold_layer" src="https://github.com/user-attachments/assets/f852ab4a-687e-4828-97fc-f64cb87b59b0" />
</p>

- [x] Integrated Azure Logic Apps for pipeline failure notification.
