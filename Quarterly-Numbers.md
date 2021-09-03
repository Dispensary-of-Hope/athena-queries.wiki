# Tables and Views in Athena
> [quarterly_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/create_quarterly_historical.txt)

> [quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/1_prod_create_quarterly_numbers.txt)

> [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt)

> [view_quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/3_prod_view_quarterly_numbers.txt)

# Step Functions and Lambdas
Step function [Quarterly_Numbers_Production_Data_Refresh](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Quarterly_Numbers_Production_Data_Refresh) runs in the order below:

1. [refresh_drop_quarterly_numbers_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_quarterly_numbers.py) 
2. [refresh_create_quarterly_numbers_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_quarterly_numbers.py)
3. [refresh_drop_quarterly_new_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_quarterly_new.py)
4. [refresh_create_quarterly_new_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_quarterly_new.py)
5. [refresh_create_view_quarterly_numbers_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_view_quarterly_numbers.py)
