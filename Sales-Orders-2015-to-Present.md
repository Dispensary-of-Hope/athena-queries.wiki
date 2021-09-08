Tables in this pipeline show **only distribution/sales orders** on or after 1/1/2015 and do not include receiving/purchase data. Fields listed in these tables after 'insulin' are historical reference values and **are not included** in the new data. These fields will eventually be removed once no longer needed for reference.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Sales_Orders_2015_to_Present.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables in Athena

> [orders_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/1_create_orders_2015_to_present.txt)
>
> * Creates table that merges historical files with a finale export **showing only distribution/sales orders** on or after 1/1/2015. Receiving/purchase data is not included in this dataset.
> 
>    * The finale export and historical files that create this table can be found in the S3 bucket - **[s3://finale-reports-bucket-prod/Finale Orders Export/](https://s3.console.aws.amazon.com/s3/buckets/finale-reports-bucket-prod?region=us-east-1&prefix=Finale+Orders+Export/&showversions=false)**.
> 
>    * [Apache Hive OpenCSVSerDe](https://docs.aws.amazon.com/athena/latest/ug/csv-serde.html) was used to merge and parse the files in the S3 bucket and is part of the create table query in Athena. _All field types must be listed as strings when creating a table using [OpenCSVSerDe](https://docs.aws.amazon.com/athena/latest/ug/serde-about.html)._ 
>
> [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt)
>
> * Creates table that pulls in all sales orders from orders_2015_to_present and adds in company_id by joining on site_Id. 
>
>    * Site_id is the field used to join because it is the only id available in the finale export. 
>
>    * Company_id was added to the table because it is used for user authentication when viewing the Quicksight reports in Bigcommerce.
>
## Step Functions & Lambdas
**Step Function [Refresh_Orders_Tables_Production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Order_Tables_Production) runs in the order below:**
> 1. [refresh_drop_sales_order_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_sales_order_tables.py)
>
>    * Drops all tables listed above
>
> 2. [refresh_create_sales_orders_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_sales_order_tables.py)
>
>    * Creates all tables listed above
>