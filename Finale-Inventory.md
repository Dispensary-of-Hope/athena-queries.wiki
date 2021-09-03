# Tables & Views in Athena
[finale_inventory](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/2_create_finale_inventory_prod_8.4.21.txt)

[view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt)

# Step Functions & Lambdas
Step function [Refresh_Finale_Inventory_Production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Inventory_Production) runs in the order below:
1. [refresh_drop_finale_inventory_table_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_finale_inventory_table.py)
> * Drops all tables listed above
2. [refresh_create_finale_inventory_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_finale_inventory.py)
> * Creates all tables listed above
3. [refresh_create_inventory_master_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_inventory_master.py)
> * Creates all views listed above