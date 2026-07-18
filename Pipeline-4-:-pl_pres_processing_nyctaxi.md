## Create the dbo.nyctaxi_yellow table

This is the initial empty table so we can load the data from the Dataflow/Stored Procedure acivities
We create the table as per the requirement, you can add the column as the convinance

```sql
CREATE TABLE dbo.nyctaxi_yellow
(
	vendor varchar(50),
	tpep_pickup_datetime date,
	tpep_dropoff_datetime date,
	pu_borough varchar(100),
	pu_zone varchar(100),
	do_borough varchar(100),
	do_zone varchar(100),
	payment_method varchar(50),
	passenger_count int,
	trip_distance FLOAT,
	total_amount FLOAT
);

```


## Data Transformation Step

<img width="1801" height="494" alt="image" src="https://github.com/user-attachments/assets/9791ca89-a3cf-401e-bdcb-0ea5ee902cd9" />


## process to presentation

In the step actual data is transform through **dataflow activity**,using **power query editor**
We can use the **SQL query** to transform the data, which help process the data faster than **dataflow activity**

Data Transformation like;

Add / remove Columns
Insert the condition
Join with another tables


<img width="1833" height="887" alt="{443C59B9-3583-490C-8EF9-EDA4F09E7B5A}" src="https://github.com/user-attachments/assets/586b4db5-9a8d-439d-b278-b1f238f2bf2f" />

## sp_insert_refined_data

Here we insert the data into the warehouse schemas under dbo.nyctaxi_yellow table which we created

```sql
CREATE PROCEDURE metadata.insert_presentation_metadata
    @pipleline_run_id varchar(255),
    @table_name varchar(255),
    @processed_date DATETIME2
AS
    INSERT INTO metadata.processing_logs (pipleline_run_id,table_processed,row_processed, latest_processed_pickup,latest_processed_date)
    SELECT 
        @pipleline_run_id as pipeline_id,
        @table_name as table_processed,
        count(*) as row_processed,
        MAX(tpep_pickup_datetime) as latest_processed_pickup,
        @processed_date as latest_processed_date
    From staging.updated_nyctaxi_yellow

```


And finally we can use this data to make power bi dashboard


