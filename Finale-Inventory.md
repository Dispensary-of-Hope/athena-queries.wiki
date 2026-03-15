Tables and views in this pipeline reference data from Finale Inventory. 

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Finale_Inventory.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
> [finale_inventory](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/2_create_finale_inventory_prod_8.4.21.txt)
>
> * Creates a table that shows stock location, on order purchases, and inventory amounts per [NDC11](https://en.wikipedia.org/wiki/National_Drug_Code) and Lot_ID. Finale inventory export can be found in S3 bucket - **[s3://finale-reports-bucket-prod/Finale Inventory/](https://s3.console.aws.amazon.com/s3/buckets/finale-reports-bucket-prod?prefix=Finale%20Inventory/&region=us-east-1)**. Multiple of the same NDC may be listed, but each should have a different Lot_ID and sublocation. The combination of NDC and Lot_ID will provide the lowest level of granularity when joining to finale_inventory.
>
>     * quantity_on_hand_units represents the total number of package units in stock
>
>     * available_to_promise_units represents the total number of package units in stock after subtracting what is on order but not shipped
>
>     * purchase_order_quantity represents the total number of package units that are on order to be received as donations
>
>     * sublocation shows where each product is stored in the Distribution Center or at Cardinal
>
>     * NDC11 stands for National Drug Code and is a unique product identifier that represents the drug name, strength, dosage form, manufacturer, and package size.
>
>     * Lot_ID is a concatenated value showing each product expiration and lot number. These values are not stored in Elsevier, but rather found on each bottle of medication that arrives at the distribution center. This value is generated in Finale and is formatted as follows - _Mfg: 12/31/2023 D357992A_ - where "12/31/2023" is the expiration date and "D357992A" is the lot number.
>
>
> [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt)
>
> * Creates a view that shows product, package, pricing, inventory, manufacturer, target list, and charitable formulary information for products we currently have in stock or that we have received previously. 
> 
>     * Pulls data from orders_historical_finale_timestamp and finale_inventory to show all possible lot_id and product_id combinations that we either currently have in stock or have received in the past.
>
>     * Product, package, and pricing information are pulled from Elsevier tables ([please see query](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt)). 
>
>     * Target list (priority) and charitable formulary information (primary) come from [iqvia_target_primary](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IQVIA%20Target%20Primary%20Pipeline/2_Create%20Table/create_iqvia_target_primary.txt). NDCs not found in Elsevier also come from this table. 
>
>     * Inventory information is pulled from [finale_inventory](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/2_create_finale_inventory_prod_8.4.21.txt)
>
>     * Manufacturer information is pulled from [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt)
>

## Step Functions & Lambdas
**Step function [Refresh_Finale_Inventory_Production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Inventory_Production) runs in the order below:**
> 1. [refresh_drop_finale_inventory_table_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_finale_inventory_table.py)
>
>     * Drops all tables listed above
>
> 2. [refresh_create_finale_inventory_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_finale_inventory.py)
>
>     * Creates all tables listed above
>
> 3. [refresh_create_inventory_master_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_inventory_master.py)
>
>     * Creates all views listed above
>