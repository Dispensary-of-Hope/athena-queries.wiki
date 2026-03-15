The tables and views in this pipeline show both historical and new quarterly number data. 

The quarterly numbers consist of 3 metrics that are reported by sites - total unique patients, total 30-day fills, and total patient encounters per quarter. Sites are required to submit these metrics by the 10th day following the quarter being reported (Ex: Q1 numbers should be submitted by 4/10).

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Quarterly_Numbers.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
> [quarterly_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/create_quarterly_historical.txt)
> * Creates table of historical quarterly number utilization from S3 Bucket - **[s3://quarterlynumbershistorical/](https://s3.console.aws.amazon.com/s3/buckets/quarterlynumbershistorical?region=us-east-1&tab=objects)**.
>
>     * This is a static table that does not have a lambda update. 
>
>     * This table is formatted the same as [quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/1_prod_create_quarterly_numbers.txt) in order to merge historical and new data through a union query. 
>
> [quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/1_prod_create_quarterly_numbers.txt)
> * Creates a table that references new data quarterly number data stored in the [AWS RDS](https://aws.amazon.com/rds/) database. This database is populated as sites enter in utilization through the quarterly number app in BigCommerce.
>
>     * This table is formatted the same as [quarterly_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/create_quarterly_historical.txt) in order to merge historical and new data through a union query. 
>
> [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt)
> * Creates a table that merges [quarterly_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/create_quarterly_historical.txt) and [quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/1_prod_create_quarterly_numbers.txt) to show both historical and new data.
>
> [view_quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/3_prod_view_quarterly_numbers.txt)
> * Creates a view from [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt) that pulls in company_id. 

## Step Functions & Lambdas
**Step function [Quarterly_Numbers_Production_Data_Refresh](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Quarterly_Numbers_Production_Data_Refresh) runs in the order below:**

> 1. [refresh_drop_quarterly_numbers_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_quarterly_numbers.py)
>    
>    * Drops table [quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/1_prod_create_quarterly_numbers.txt)
> 
> 2. [refresh_create_quarterly_numbers_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_quarterly_numbers.py)
>
>    * Creates table [quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/1_prod_create_quarterly_numbers.txt)
>
> 3. [refresh_drop_quarterly_new_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_quarterly_new.py)
>
>    * Drops table [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt)
>
> 4. [refresh_create_quarterly_new_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_quarterly_new.py)
>
>    * Creates table [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt)
>
> 5. [refresh_create_view_quarterly_numbers_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_view_quarterly_numbers.py)
>
>    * Creates view [view_quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/3_prod_view_quarterly_numbers.txt)
>
