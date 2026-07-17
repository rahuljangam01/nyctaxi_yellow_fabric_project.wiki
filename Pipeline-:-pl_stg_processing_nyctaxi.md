# Overall Pipeline

<img width="1406" height="355" alt="image" src="https://github.com/user-attachments/assets/8519ddd0-6d17-4f6f-97cd-68506a3c3019" />

***

## Latest Process Data

In the first step we create the **Scrip Activity** where i can ge the latest process data from while running the pipeline from **copying to statging** 3rd step

`select top 1 
latest_processed_pickup 
from metadata.processing_log 
where table_processed = 'staging_nyctaxi_yellow'
order by latest_processed_pickup desc;`

***

## v_date

**Pipeline expression** for v_date Set Variable activity. after taking the latest date from first step v_date step add 1 month in it to process the next month data in to the 3rd step copying to staging

`@formatDateTime(addToTime(activity('Latest Processed Date').output.resultSets[0].rows[0].latest_processed_pickup, 1, 'Month'), 'yyyy-MM')`

***

## copy_staging

here paraquet file is loaded by giving source and destination using copy data activity make it some dyanamic so that data process as per the date.

<img width="1840" height="902" alt="{63D527E0-8297-4DAB-8D55-0021A9375D10}" src="https://github.com/user-attachments/assets/c780beec-5f6f-47ff-8ead-0936cdfd127c" />

***

## v_end_date

Pipeline expression for **v_end_date **Set Variable activity

`@addToTime(concat(variables('v_date'), '-01'),1,'Month')`

***

## SP Removing Outlier Dates

For the Stored Procedure Activity “SP Removing Outlier Dates”.

Create the Stored Procedure stg.data_cleaning_stg in the Data Warehouse using the code below

`create procedure stg.data_cleaning_stg
@end_date datetime2,
@start_date datetime2
as
delete from stg.nyctaxi_yellow where tpep_pickup_datetime < @start_date or tpep_pickup_datetime > @end_date;`

<img width="825" height="282" alt="{0390820B-44D4-471D-A254-C4296A24FEA1}" src="https://github.com/user-attachments/assets/0e6f5df4-198e-4254-b8ee-caab9fae15cd" />

***


## SP Loading Staging Metadata

For the Stored Procedure Activity “SP Loading Staging Metadata”.

Code to create the metadata.processing_log table.

`create schema metadata;`

`create table metadata.processing_log
(
	pipeline_run_id varchar(255), 
	table_processed varchar(255), 
	rows_processed INT, 
	latest_processed_pickup datetime2(6),
	processed_datetime datetime2(6)
);`

Created the Stored Procedure **metadata.insert_staging_metadata** in the Data Warehouse using the code below.

`CREATE PROCEDURE metadata.insert_staging_metadata
    @pipeline_run_id VARCHAR(255),
    @table_name VARCHAR(255),
    @processed_date DATETIME2
AS
    INSERT INTO metadata.processing_log (pipeline_run_id, table_processed, rows_processed, latest_processed_pickup, processed_datetime)
    SELECT
        @pipeline_run_id AS pipeline_id,
        @table_name AS table_processed,
        COUNT(*) AS rows_processed,
        MAX(tpep_pickup_datetime) AS latest_processed_pickup,
        @processed_date AS processed_datetime
    FROM stg.nyctaxi_yellow;`

<img width="869" height="331" alt="{653EBF2E-5DBD-4F3C-ACBF-62BB5BED7CE5}" src="https://github.com/user-attachments/assets/a83bd8f7-2e3b-4d21-8022-3829fbb4ea49" />





