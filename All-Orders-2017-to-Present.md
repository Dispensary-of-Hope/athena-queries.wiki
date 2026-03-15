Tables in this pipeline show **both distribution/sales and receiving/purchase orders** on or after 1/1/2017. Fields listed in these tables after 'insulin' are historical reference values and **are not included** in the new data. These fields will eventually be removed once no longer needed for reference.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/All_Orders_2017_to_Present.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena

> [orders_historical_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/1_create_orders_historical_finale.txt)
>
> * Creates table that merges historical files with a finale export **showing both distribution/sales and receiving/purchase orders** on or after 1/1/2017.
>
>    * The finale export and historical files that create this table can be found in the S3 bucket - **[s3://finale-reports-bucket-prod/Finale Overwrite/](https://s3.console.aws.amazon.com/s3/buckets/finale-reports-bucket-prod?prefix=Finale%20Overwrite/&region=us-east-1)**. 
>
>    * [Apache Hive OpenCSVSerDe](https://docs.aws.amazon.com/athena/latest/ug/csv-serde.html) was used to merge and parse the files in the S3 bucket and is part of the create table query in Athena. _All field types must be listed as strings when creating a table using [OpenCSVSerDe](https://docs.aws.amazon.com/athena/latest/ug/serde-about.html)._ 
>
> [orders_historical_finale_date](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/2_create_orders_historical_finale_date.txt)
>
> * Creates table from [orders_historical_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/1_create_orders_historical_finale.txt) that formats ship_date, receive_date, and expire_dt into strings that are able to be converted to timestamps.
>
> [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt)
>
> * Creates table from [orders_historical_finale_date](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/2_create_orders_historical_finale_date.txt) that casts ship_date, receive_date, and expire_dt to timestamps.
>
>[view_orders_finale_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/4_view_orders_finale_historical.txt)
>
> * Creates view from [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt) for reference and casts total_units to bigint
>


## Step Functions & Lambdas

**Step function [Refresh_Finale_Orders_Production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Orders_Production) runs in the order below:**

> 1.  [refresh_drop_finale_orders_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_finale_orders.py)
>
>     * Drops all tables listed above 
>
> 2.  [refresh_create_finale_orders_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_finale_orders_table.py)
>     * Creates all tables listed above
>
> 3.  [refresh_create_finale_orders_view_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_finale_orders_view.py)
>     * Creates or replaces all views listed above
>