# Tables & Views in Athena:
* [brand_generic_status](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/1_create_brand_generic_status.txt)
* [company](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/2_Create_company.txt)
* [ncpdp_unit](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/3_Create_ncpdp_unit.txt)
* [package](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/4_Create_package.txt)
* [package_ssms](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/5_Create_package_ssms.txt)
* [price_type](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/6_create_price_type.txt)
* [price_year](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/7_Create_price_year.txt)
* [product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/8_create_product.txt)
* [product_ssms](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/9_create_product_ssms.txt)
* [therapeutic_concept](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/10_create_therapeutic_concept.txt)
* [therapeutic_concept_tree](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/11_create_therapeutic_concept_tree.txt)
* [therapeutic_concept_tree_denorm](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/12_create_therapeutic_concept_tree_denorm.txt)
* [therapeutic_concept_tree_specific_product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/13_create_therapeutic_concept_tree_specific_product.txt)
* [prod_elsevier_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/14_prod_elsevier_1_8.4.21.txt)
* [prod_elsevier_2_aggregate_drugclass](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/15_prod_elsevier_2_aggregate_drugclass_8.4.21.txt)
* [view_elsevier_drugclass_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/16_prod_elsevier_3_drugclass_convert_8.4.21.txt)

# Step Functions & Lambdas

Step function [Refresh_Elsevier_Tables_Production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/stepfunctions/statemachine/Refresh_Elsevier_Tables_Production) runs in the order below:
1. [refresh_drop_elsevier_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_elsevier_tables.py) 
> * Drops all tables listed above
2. [refresh_create_elsevier_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_elsevier_tables.py)
> * Creates all tables listed above
3. [refresh_create_elsevier_views_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_elsevier_views.py)
> * Creates all views listed above
