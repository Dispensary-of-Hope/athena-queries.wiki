The tables and views in this pipeline are used to generate reports for monitoring and tracking data in the new IT system.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/IT_and_Analytics.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
> [missing_drugclass_bigcommerce](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IT%20_%20Analytics%20Pipeline/2_create_missing_drugclass_bigcommerce.txt)
> * Creates table that shows NDCs with missing drug classes in BigCommerce. Products without assigned drug classes will not show up in the BigCommerce store and will need to be manually updated.
>
>     * Table created from BigCommerce export in S3 Bucket - **[s3://bigcommerce-products-production/](https://s3.console.aws.amazon.com/s3/buckets/bigcommerce-products-production?region=us-east-1&tab=objects)** 
>
> [view_missing_drugclass](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IT%20_%20Analytics%20Pipeline/3_create_view_missing_drugclass.txt)
> * Creates table that shows NDCs without assigned drug classes in both Finale and BigCommerce

## Lambdas

**Lambdas run in the order below:**

> 1. [get-BigCommerce-missing-drug-class-production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/get-bigCommerce-missing-drug-class-production?tab=code)
>
>     * Creates a .csv file showing missing drug classes in **[s3://bigcommerce-products-production/](https://s3.console.aws.amazon.com/s3/buckets/bigcommerce-products-production?region=us-east-1&tab=objects)**
>
> 2. [refresh_it_and_analytics_dashboard_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_it_and_analytics_dashboard_production?tab=code)
>
>     * Drops and Creates all tables and views listed above
>