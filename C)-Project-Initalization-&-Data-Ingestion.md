# Step 1: Workspace Creation and Data Ingestion

The project begins by creating a dedicated Microsoft Fabric Workspace, which serves as the central environment for managing all project artifacts, including the Lakehouse, Data Factory Pipelines, Dataflows, Warehouse, Semantic Model, and Power BI reports.

**Worksapce Name : Learn _Fabric**

## Creating the Lakehouse

Within the workspace, a Lakehouse is created to leverage OneLake, Microsoft's unified storage layer. The Lakehouse acts as the landing zone for all raw source data before it undergoes transformation.

### Data Ingestion

The raw datasets are uploaded to the Files section of the Lakehouse (Landing Layer). The dataset consists of:
1. Five months of NYC Taxi Trip data in Parquet format(Jan,Feb,Mar,Apr,May 2026).
2. One Taxi Zone Lookup file in CSV format containing location information used to enrich the trip records.

These files are stored in OneLake without any modifications, ensuring that the original source data is preserved for traceability and future reprocessing if required.

### Dataset Overview

_**Data view is from lakehouse (File Format is Parquet)**_
<img width="1832" height="872" alt="{FE5D8354-7CC5-4710-89AD-6885FD1A25C6}" src="https://github.com/user-attachments/assets/31441b8b-8105-4245-8484-d17ce8867d49" />

_**Data view is from lakehouse (File Format is csv)**_
<img width="1820" height="884" alt="{94D42FEA-277D-4CEF-A648-4326BB8576B0}" src="https://github.com/user-attachments/assets/db4dec2e-e1d3-473a-8fd2-d233d3d20e7f" />

At this stage, the data is stored in its raw form and serves as the input for the subsequent ETL pipeline, where it is moved to the Staging layer for cleansing and transformation.

