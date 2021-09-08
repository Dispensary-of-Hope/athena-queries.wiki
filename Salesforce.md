Tables in this pipeline reference Salesforce account, opportunity, contact, and user objects. 

Skyvia is used to pull in fields directly from Salesforce objects and store in S3 as .csv files. This data is then cleaned through a lambda function to correct parsing errors.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Salesforce.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables in Athena
> [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt)
> * Creates table from the Salesforce account export located in the S3 Bucket - **[s3://salesforceobjectexport/Account_clean/](https://s3.console.aws.amazon.com/s3/buckets/salesforceobjectexport?region=us-east-1&prefix=Account_clean/&showversions=false)**
>
>     * The ID field in this table is assigned to health systems, manufacturers, distributors, and individual accounts. 
>
>     * Field names ending in "__c" represent custom fields in Salesforce
>
> [sf_opportunity](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/2_creating%20sf_opportunity%20table%20using%20OpenCSVSerde.txt)
> * Creates table from the Salesforce opportunity export located in the S3 Bucket - **[s3://salesforceobjectexport/Opportunity_clean/](https://s3.console.aws.amazon.com/s3/buckets/salesforceobjectexport?region=us-east-1&prefix=Opportunity_clean/&showversions=false)**
>
>     * The amount field represents the subscription fee. However, there are multiple active and retired opportunities per account. Field values need to be filtered appropriately to show the correct amount. 
>
>     * Accountid can be joined to ID in the [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) table to show opportunities for each account.
>
> [sf_contact](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/3_creating%20sf_contact%20table%20using%20OpenCSVSerde.txt)
>
> * Creates table from the Salesforce contact export located in the S3 Bucket - **[s3://salesforceobjectexport/Contact_clean/](https://s3.console.aws.amazon.com/s3/buckets/salesforceobjectexport?region=us-east-1&prefix=Contact_clean/&showversions=false)**
>
>     * Accountid can be joined to ID in the [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) table to show site contact information. 
>
> [sf_user](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/4_creating%20sf_user%20using%20OpenCSVSerde.txt)
>
> * Creates table from the Salesforce user export located in the S3 Bucket - **[s3://salesforceobjectexport/User_clean/](https://s3.console.aws.amazon.com/s3/buckets/salesforceobjectexport?region=us-east-1&prefix=User_clean/&showversions=false)**
>
>     * ID can be joined to ownerid in the [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) table to show account owner information. 
>
> [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt)
>
> * Creates table referencing [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt),  [sf_user](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/4_creating%20sf_user%20using%20OpenCSVSerde.txt),  and [sf_opportunity](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/2_creating%20sf_opportunity%20table%20using%20OpenCSVSerde.txt) showing information for all active accounts and related health systems.
>
>     * Health_system__c in the sf_account table needs to be recursively joined to the ID field in the same table.
>
>     * Active sites are filtered on account_record_type_text__c as 'Active Access Site' and type as 'Active' in the [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) table.
>
## Step Functions & Lambdas
**Step function [refresh_salesforce_data_production](https://console.aws.amazon.com/states/home?region=us-east-1#/executions/details/arn:aws:states:us-east-1:276910288805:execution:refresh_salesforce_data_production:bcafbc49-146c-24ac-cf53-3d85389d6094_acf7a102-4797-bd83-c14c-9158d962e2fe) runs in the order below:**
> 1. [refresh_drop_salesforce_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_salesforce_tables.py)
>
>     * Drops all tables listed above
>
> 2. [salesforce-object-python-cleanup](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/c55f04dc4513e536b42d90a854e1ae2ea77b47f6/python-lambdas/salesforce-object-python-cleanup.py)
>
>     * Cleans up the Salesforce .csv files to correct parsing errors
>
> 3. [refresh_create_salesforce_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/c55f04dc4513e536b42d90a854e1ae2ea77b47f6/etl-lambdas/refresh_create_salesforce_tables.py)
>
>     * Creates all tables listed above
>