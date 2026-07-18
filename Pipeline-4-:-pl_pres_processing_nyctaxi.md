## Data Transformation Step

<img width="1801" height="494" alt="image" src="https://github.com/user-attachments/assets/9791ca89-a3cf-401e-bdcb-0ea5ee902cd9" />


## process to presentation

In the step actual data is transform through **dataflow activity**,using **power query editor**

Data Transformation like;

Add / remove Columns
Insert the condition
Join with another tables


<img width="1833" height="887" alt="{443C59B9-3583-490C-8EF9-EDA4F09E7B5A}" src="https://github.com/user-attachments/assets/586b4db5-9a8d-439d-b278-b1f238f2bf2f" />

## sp_insert_refined_data

Here we insert the data into the warehouse schemas under dbo.nyctaxi_yellow table which we created

`CREATE PROCEDURE metadata.insert_presentation_metadata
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
    From staging.updated_nyctaxi_yellow`


And finally we can use this data to make power bi dashboard


