Tables and views in this pipeline reference data from Finale Inventory. 

# Tables & Views in Athena
[finale_inventory](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/2_create_finale_inventory_prod_8.4.21.txt)
> Creates a table that shows stock location, on order purchases, and inventory amounts per [NDC11](https://en.wikipedia.org/wiki/National_Drug_Code) and Lot_ID. Multiple of the same NDC may be listed but each should have a different Lot_ID and sublocation. The combination of NDC and Lot_ID will provide the lowest level of granularity when joining to finale_inventory.
 
> * **quantity_on_hand_units** - represents the total number of package units in stock
> * **available_to_promise_units** - represents the total number of package units in stock after subtracting what is on order but not shipped
> * **purchase_order_quantity** - represents the total number of package units that are on order to be received as donations
> * **sublocation** - shows where each product is stored in the Distribution Center or at Cardinal
> * **NDC11** - stands for National Drug Code and is a unique product identifier that represents the drug name, strength, dosage form, manufacturer, and package size.
> * **Lot_ID** - a concatenated value showing each product expiration and lot number. These values are not stored in Elsevier, but rather found on each bottle of medication that arrives at the distribution center. This value is generated in Finale and is formatted as follows - _Mfg: 12/31/2023 D357992A_ - where "12/31/2023" is the expiration date and "D357992A" is the lot number.

[view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt)

# Step Functions & Lambdas
Step function [Refresh_Finale_Inventory_Production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Inventory_Production) runs in the order below:
1. [refresh_drop_finale_inventory_table_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_finale_inventory_table.py)
> * Drops all tables listed above
2. [refresh_create_finale_inventory_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_finale_inventory.py)
> * Creates all tables listed above
3. [refresh_create_inventory_master_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_inventory_master.py)
> * Creates all views listed above