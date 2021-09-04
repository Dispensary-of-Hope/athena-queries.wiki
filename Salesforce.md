Tables in this pipeline reference Salesforce account, opportunity, contact, and user objects. 

Skyvia is used to pull in fields directly from Salesforce objects and store in S3 as .csv files. This data is then cleaned through a lambda function to correct parsing errors.

# Tables in Athena
> [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt)
> * Creates table from Salesforce account object export located in the S3 Bucket - **[s3://salesforceobjectexport/Account_clean/](https://s3.console.aws.amazon.com/s3/buckets/salesforceobjectexport?region=us-east-1&prefix=Account_clean/&showversions=false)**
>
> [sf_opportunity](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/2_creating%20sf_opportunity%20table%20using%20OpenCSVSerde.txt)
> * Creates table from Salesforce opportunity object export located in the S3 Bucket - **[s3://salesforceobjectexport/Opportunity_clean/](https://s3.console.aws.amazon.com/s3/buckets/salesforceobjectexport?region=us-east-1&prefix=Opportunity_clean/&showversions=false)**
>
> [sf_contact](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/3_creating%20sf_contact%20table%20using%20OpenCSVSerde.txt)
>
>
> [sf_user](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/4_creating%20sf_user%20using%20OpenCSVSerde.txt)
>
>
> [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt)
>
>
# Step Functions & Lambdas
Step function [refresh_salesforce_data_production](https://console.aws.amazon.com/states/home?region=us-east-1#/executions/details/arn:aws:states:us-east-1:276910288805:execution:refresh_salesforce_data_production:bcafbc49-146c-24ac-cf53-3d85389d6094_acf7a102-4797-bd83-c14c-9158d962e2fe) runs in the order below:
1. [refresh_drop_salesforce_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_salesforce_tables.py)
> * Drops all tables listed above
2. [salesforce-object-python-cleanup](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/c55f04dc4513e536b42d90a854e1ae2ea77b47f6/python-lambdas/salesforce-object-python-cleanup.py)
> * Cleans up the Salesforce .csv files in order to parse correctly
3. [refresh_create_salesforce_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/c55f04dc4513e536b42d90a854e1ae2ea77b47f6/etl-lambdas/refresh_create_salesforce_tables.py)
> * Creates all tables listed above