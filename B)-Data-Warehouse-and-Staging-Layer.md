# Step 2: Creating the Data Warehouse and Loading Staging Data

After successfully ingesting the raw data into the Lakehouse, the next step is to create a Microsoft Fabric Data Warehouse. The Data Warehouse serves as the Staging Layer, where the raw data is structured, cleaned, and prepared for further transformation before being moved to the presentation layer.

## Creating the Data Warehouse
A new Data Warehouse is created within the same Microsoft Fabric workspace. This provides a relational storage environment that supports SQL queries, data transformations, and efficient analytical processing.

## Loading Data Using Data Factory Pipeline

To move data from the Lakehouse to the Data Warehouse, a **Data Factory Pipeline** is created using the **Copy Data activity**.

### Source
Lakehouse (OneLake Files)
Taxi Zone Lookup CSV file

The pipeline reads the Taxi Zone Lookup CSV file stored in the Lakehouse Files section.

### Destination
Microsoft Fabric Data Warehouse

Staging Schema

The Copy Data activity loads the CSV data into a staging table within the Data Warehouse. During this process, the source columns are mapped to the corresponding destination columns, and appropriate data types are assigned.

## Pipeline Workflow

Lakehouse (OneLake Files)

        │
        ▼
Taxi Zone Lookup.csv

        │
        ▼
Data Factory Pipeline

        │
   Copy Data Activity

        │
        ▼
Data Warehouse

        │
        ▼
Staging Table (Taxi Zone)

