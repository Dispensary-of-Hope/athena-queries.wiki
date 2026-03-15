The tables and views in this pipeline show site and health system utilization. These are primarily referenced in the account management and network expansion reports.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/AM_and_NE_reports.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
> [ne_exec_db_totals](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/3_create_ne_exec_db_totals.txt)
> * Creates table from [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt), [view_quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/3_prod_view_quarterly_numbers.txt), and [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt) that shows quarterly number totals of each health system. This compares product utilization during the first year of the program to total utilization since joining. 
>
> [retired_and_active_sites](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/4_create_retired_and_active_sites.txt)
>
> * Creates table from [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) and [sf_user](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/4_creating%20sf_user%20using%20OpenCSVSerde.txt) that shows health system and account information for all sites, including ones that are retired.
>
> [historical_doses_wac_shipped](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/5_create_historical_doses_wac_shipped.txt)
>
> * Creates table from S3 bucket - **[s3://historical-data-powerbi/historical_doses_wac_shipped/](https://s3.console.aws.amazon.com/s3/buckets/historical-data-powerbi?region=us-east-1&prefix=historical_doses_wac_shipped/&showversions=false)** - that shows all doses and WAC value shipped to accounts through 12/31/2018.
>
>    * This data was pulled from PowerBI to make up for difficulties in aggregating data prior to 2019.
>
> [historical_doses_wac_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/6_create_historical_doses_wac_timestamp.txt)
>
> * Creates table from [historical_doses_wac_shipped](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/5_create_historical_doses_wac_shipped.txt) that shows all doses and WAC value shipped to accounts through 12/31/2018 and **includes timestamp values.**
>
> [view_missing_quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/10_create_view_missing_quarterly_numbers.txt)
>
> * Creates table from [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt) and [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt) that lists all sites that have not reported quarterly numbers for the most recent quarter.
>
>    * This table excludes sites that have joined after the 10th day of each quarter. 
> 
> [view_planned_usage_tracking_usage_tracking](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/11_create_view_planned_usage.txt)
>
> * Creates table from [donor_report_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/2_donor_report1.txt) that shows site ordering trends of Planned vs. Excess inventory. 
>
>     * For the purpose of this report, Mylan products were labeled as "Planned" and non-Mylan products were labeled as "Excess".
>
>
> [view_planned_usage_tracking_currently_in_stock](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/12_create_view_planned_usage_in_stock.txt)
>
> * Creates table from [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) that shows Planned products currently in inventory.
>
>     * For the purpose of this report, Mylan products were labeled as "Planned" and non-Mylan products were labeled as "Excess".
>
> [view_ehope_reports](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/13_create_view_ehope_reports.txt)
>
> * Creates table from [donor_report_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/2_donor_report1.txt), [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt), [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt), [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt), [view_elsevier_drugclass_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/16_prod_elsevier_3_drugclass_convert_8.4.21.txt), and [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt) that shows site specific information for quarterly numbers and distribution/sales.   
>
> [view_ne_exec_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/7_create_view_NE_exec_dashboard.txt)
>
> * Creates view from [historical_doses_wac_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/6_create_historical_doses_wac_timestamp.txt), [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt), [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt), [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt), and [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt) that shows health system and site information for quarterly number and distribution/sales for **active sites only.**
>
>    * Union query merges quarterly number utilization, distribution data prior to Jan. 2019, and distribution data after Jan. 2019. 
>
> [view_retired_active_sites](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/8_create_view_retired_active_sites.txt)
>
> * Creates view from [historical_doses_wac_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/6_create_historical_doses_wac_timestamp.txt), [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt), [orders_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/1_create_orders_2015_to_present.txt), [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt), [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt), and [retired_and_active_sites](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/4_create_retired_and_active_sites.txt) that shows health system and site information for quarterly number and distribution/sales for **active sites and retired sites.** 
>
>     * Union query merges quarterly number utilization, distribution data prior to Jan. 2019, and distribution data after Jan. 2019.
>
> [view_am_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/9_create_view_am_dashboard.txt)
>
> * Creates view from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt), [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt), [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt), and [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt) that shows health system and site distribution and quarterly numbers for all active accounts.   
>

## Step Functions & Lambdas
**Step function [refresh_ne_and_am_dashboards_production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:refresh_ne_and_am_dashboards_production) runs in the order below:**
> 1. [refresh_drop_AM_and_NE_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_AM_and_NE_production?tab=code)
>    * Drops table [ne_exec_db_totals](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/3_create_ne_exec_db_totals.txt)
and [retired_and_active_sites](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/4_create_retired_and_active_sites.txt)
> 2. [refresh_create_AM_and_NE_tables_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_AM_and_NE_tables_production?tab=code)
>
>    * Creates tables and views [ne_exec_db_totals](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/3_create_ne_exec_db_totals.txt), [retired_and_active_sites](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/4_create_retired_and_active_sites.txt), [historical_doses_wac_shipped](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/5_create_historical_doses_wac_shipped.txt), [historical_doses_wac_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/2_Create%20Table/6_create_historical_doses_wac_timestamp.txt), and [view_planned_usage_tracking_currently_in_stock](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/12_create_view_planned_usage_in_stock.txt)
>
> 3. [refresh_create_view_AM_and_NE_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_views_AM_and_NE_production?tab=code)
>
>    * Creates views [view_missing_quarterly_numbers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/10_create_view_missing_quarterly_numbers.txt), [view_planned_usage_tracking_usage_tracking](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/11_create_view_planned_usage.txt), [view_ehope_reports](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/13_create_view_ehope_reports.txt), [view_ne_exec_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/7_create_view_NE_exec_dashboard.txt), [view_retired_active_sites](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/8_create_view_retired_active_sites.txt), and [view_am_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/AM%20_%20NE%20Pipeline/3_Create_or_Replace_Views/9_create_view_am_dashboard.txt)
>
