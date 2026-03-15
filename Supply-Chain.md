The tables and views in this pipeline show donor activity and ordering trends. These are primarily referenced in the supply chain reports.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Supply_Chain.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
> [historical_donations](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1a_create_historical_donations.txt)
>
> * Creates table from S3 bucket - **[s3://historical-data-powerbi/historical_donations/](https://s3.console.aws.amazon.com/s3/buckets/historical-data-powerbi?region=us-east-1&prefix=historical_donations/&showversions=false)** - to show aggregate doses donated per manufacturer prior to 2018.
>
>     * This data was pulled from PowerBI to make up for difficulties in aggregating data prior to 2018. 
>
>     * This table is merged with [view_donor_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/3_view_donor_report.txt) to create [donor_total_doses](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/4_donor_total_doses.txt).
>
> [date_table](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1b_create_date_table.txt)
>
> * Creates table from S3 bucket - **[s3://historical-data-powerbi/datestable/](https://s3.console.aws.amazon.com/s3/buckets/historical-data-powerbi?region=us-east-1&prefix=datestable/&showversions=false)** - that can be used to join multiple date fields to one filter value.
> 
>
> [drug_class_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1c_create_drug_class_convert.txt)
>
> * Creates table from S3 bucket - **[s3://elsevier-exports/drug_class_convert/](https://s3.console.aws.amazon.com/s3/buckets/elsevier-exports?prefix=drug_class_convert/&region=us-east-1)** - that maps one primary drug class to an array of Parent2 drug classes for each drug.
>
>    * Parent2 is the first tier drug class in the [therapeutic_concept_tree_denorm](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/12_create_therapeutic_concept_tree_denorm.txt) table
>
>    * Every unique drug (name, strength, dosage form) should map to one drug class to prevent duplicate values. However, sometimes drugs can fall under more than one drug class. To prevent duplicates, this table maps the first tier drug class in Elsevier back to one value instead of multiple.
>
> [donor_id_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1d_donor_id_finale.txt)
>
> * Creates table from [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt) that shows donor_id values for all NDCs received to date.
>
>    * The lot_id is formatted slightly differently in the Finale export compared to historical data. _(Ex: historical = Mfg: **07**/31/2023 D357992A vs. Finale export = Mfg: **7**/31/2023 D357992A)_. 
>
>    * This query accounts for differences in lot_id formatting and considers all unique combinations of product_id, lot_id, and donor_id.
>
> [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt)
>
> * Creates table from [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) to show all regular donors listed as active in Salesforce.
>
> [donor_report_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/2_donor_report1.txt)
>
> * Creates table from [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt), [donor_id_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1d_donor_id_finale.txt), [elsevier_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/14_prod_elsevier_1_8.4.21.txt), [iqvia_target_primary](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IQVIA%20Target%20Primary%20Pipeline/2_Create%20Table/create_iqvia_target_primary.txt), and [site_info](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/5_create_site_info.txt) that pulls in all shipping and receiving order information linked to manufacturer and site.
>
>    * Shipping and receiving data prior to 2018 were excluded since there were several missing NDCs prior to that period.
>
>    * Site_ID 194 was excluded to filter out drugs sent to destruction.
>
> [donor_total_doses](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/4_donor_total_doses.txt)
>
> * Creates table from [historical_donations](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1a_create_historical_donations.txt) (pre 2018) merged with [view_donor_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/3_view_donor_report.txt) (post 2018) to show total doses donated per manufacturer.
>
> [distribution_receiving_destruction](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/1_create_distribution_receiving_destruction_8.4.21.txt)
>
> * Creates table from [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt) that shows distribution, receiving, and destruction side by side.
>
>    * Data prior to 2019 is excluded since several null NDC values exist prior to that time period.
>
> [manufacturer_offers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/1_create_offers.txt)
> * Creates table from S3 bucket - **[s3://historical-data-powerbi/offers/](https://s3.console.aws.amazon.com/s3/buckets/historical-data-powerbi?region=us-east-1&prefix=offers/&showversions=false)** - that shows all manufacturer offers to date.
>
>    * Data updated regularly in Excel file titled, _"All short dated offers running total"_. This file is converted to .csv and manually uploaded to S3 by the IT team. The NDC, WAC, AWP, and date fields need to be formatted prior to upload.  
>    
> [scotts_db_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/2_create%20scotts_db_1.txt)
>
> * Creates table from [iqvia_target_primary](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IQVIA%20Target%20Primary%20Pipeline/2_Create%20Table/create_iqvia_target_primary.txt) and [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) that shows target list and primary/flex total products broken down by priority.
>
>    * Primary, flex, and target list totals are listed as separate field values in the category column.
>
> [at_risk_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/5_at_risk_donors.txt)
>
> * Creates table from [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt) and [view_donor_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/3_view_donor_report.txt) that shows donors that have not donated in the past 9 months
>
> [manufacturer_offers_past_year](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/6_mfg_offers_past_year.txt)
>
> * Creates table from [manufacturer_offers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/1_create_offers.txt) that shows manufacturers that have offered donations in the past year.
>
> [purchase_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/3_create_purchase_2015_to_present.txt)
>
> * Creates table from S3 bucket - **[s3://finale-reports-bucket-prod/Finale Purchase Orders Export/](https://s3.console.aws.amazon.com/s3/buckets/finale-reports-bucket-prod?region=us-east-1&prefix=Finale+Purchase+Orders+Export/&showversions=false)** - that merges historical purchase order data with a purchase order export from Finale Inventory. 
>
> [donor_receipts](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/4_create_donor_receipts.txt)
>
> * Creates table from [purchase_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/3_create_purchase_2015_to_present.txt), [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt), and [sf_contact](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/3_creating%20sf_contact%20table%20using%20OpenCSVSerde.txt) that shows what has been received/purchased from each donor since 2015.
>
> [view_donor_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/3_view_donor_report.txt)
>
> * Creates table from [donor_report_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/2_donor_report1.txt), [drug_class_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1c_create_drug_class_convert.txt), and [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt) that shows manufacturer and site distribution/sales and receiving/purchases since 2018. 
>
>     * The union query replaces null total_doses and total_wac state values with "0". This allows for conditional formatting of zero values in Quicksight. The purpose is to fill in states on the map that are not receiving medications from each manufacturer.
>
> [view_ordering_tool](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/2_create_view_ordering_tool_8.16.21.txt)
>
> * Creates table from [distribution_receiving_destruction](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/1_create_distribution_receiving_destruction_8.4.21.txt), [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt), and [view_elsevier_drugclass_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/16_prod_elsevier_3_drugclass_convert_8.4.21.txt) that shows distribution, receiving, destruction, inventory, and current purchase orders side-by-side. 
>
>     * [distribution_receiving_destruction](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/1_create_distribution_receiving_destruction_8.4.21.txt) and [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) joined on both product_id and lot_id to prevent duplicates.
>
> [view_scotts_db](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/3_create_view_scotts_db.txt)
>
> * Creates table from [scotts_db_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/2_create%20scotts_db_1.txt) that shows the number of target list and primary/flex unique products broken down by priority and in-stock values.
>
> [view_target_list_products](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/4_view_target_list_products.txt)
>
> * Creates table from [iqvia_target_primary](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IQVIA%20Target%20Primary%20Pipeline/2_Create%20Table/create_iqvia_target_primary.txt) and [view_ordering_tool](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/2_create_view_ordering_tool_8.16.21.txt) to show all target list products received and in-stock.
>
> [view_pams_db](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/5_Create_Pam_s_Dashboard/view_pams_dashboard.txt)
>
> * Creates table from [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) and [view_donor_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/3_view_donor_report.txt) that shows inventory status and _On Hand % of Par Level_ values for all primary products.  
>
>    * The _On Hand % of Par Level_ compares current in-stock amounts to the past 6 months of distribution.
>
> [view_insulin_tracker](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/7_Create_Insulin_Tracker/1_create_view_insulin_tracker.txt)
>
> * Creates table from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt) and [sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt) that shows changes in insulin distribution/sales month-over-month.
>
>    * The union query replaces null values with zeroes for all possible date, site, and drug combinations. Replacing nulls with zeroes allows for more accurate month-over-month calculations in Quicksight.
> 
> [view_rd_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Supply%20Chain%20Pipeline/8_Create_Receiving_Distributing_P1_Dashboard/view_rd_dashboard.txt)
>
> * Creates view from [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/090832963beb13bf92a798c109e815f1e4ec7d42/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt), 
[donor_id_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1d_donor_id_finale.txt), 
[date_table](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1b_create_date_table.txt), 
[sf_account](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Salesforce%20Pipeline/3_Create%20Tables/1_creating%20sf_account%20table%20using%20OpenCSVSerde.txt), 
[view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/b7c4e4cd323b18b15ae9b0f290114df8ad648267/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt), 
[view_elsevier_drugclass_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/6692e2eaf87e4a72ca88fc9a8bcf0eb5b8255d3e/Elsevier%20GSD%20Pipeline/2_Create%20Table/16_prod_elsevier_3_drugclass_convert_8.4.21.txt), 
and 
[regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt) 
that shows unit totals for received and distributed drugs, WAC totals and per unit WAC for drugs, the name of the donor for any received drugs, the name of the site drugs were distributed to, information for the drug (priority, product name, product id, and lot id), and the date of receipt/distribution.  
>
>    * Data prior to 2019 is excluded due to missing NDC values prior to that time period.
>
>    * Each row is unique to the date and product/lot id for an order that was received or distributed on that date.
>
>    * Small and large DoH sticker products are excluded from the results.
>
> [view_drd_time_series](https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Supply%20Chain%20Pipeline/8_Create_Receiving_Distributing_P1_Dashboard/view_drd_time_series.txt)
>
> * Creates a view from [view_ordering_tool](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/2_create_view_ordering_tool_8.16.21.txt) and [date_table](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1b_create_date_table.txt) that shows total units received, distributed, and destroyed by day, with additional columns showing these totals for the priority 1 subset.
>
>    * Data prior to 2019 is excluded due to missing NDC values prior to that time period.
>
>    * Each row is unique to the date.
>
>    * Small and large DoH sticker products are excluded from the results.
>

## Step Functions & Lambdas
**Step function [refresh_donor_receipts_production](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:refresh_donor_receipts_production) runs in the order below:**
> 1. [refresh_drop_donor_receipts_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_donor_receipts_production?tab=code)
>
>    * Drops tables [purchase_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/3_create_purchase_2015_to_present.txt)
and [donor_receipts](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/4_create_donor_receipts.txt)
>
> 2. [refresh_create_donor_receipts_table_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_donor_receipts_table_production?tab=code)
>
>    *  Creates tables [purchase_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/3_create_purchase_2015_to_present.txt)
and [donor_receipts](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/6_Create_Donor_Receipts/4_create_donor_receipts.txt)
> 


**Step function [refresh_supply_chain_data_production](https://console.aws.amazon.com/states/home?region=us-east-1#/executions/details/arn:aws:states:us-east-1:276910288805:execution:refresh_supply_chain_data_production:76453f3e-991d-57c0-fb2c-4dab0ea3d2cf_2bb2aabf-c344-c4b8-16fc-5c11f3f47478) runs in the order below:**
> 1. [refresh_drop_donor_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_donor_tables.py)
>      
>    * Drops tables [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt), [donor_report_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/2_donor_report1.txt), [donor_total_doses](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/4_donor_total_doses.txt), [historical_donations](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1a_create_historical_donations.txt), [date_table](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1b_create_date_table.txt), [drug_class_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1c_create_drug_class_convert.txt), and [donor_id_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1d_donor_id_finale.txt)
>
> 2. [refresh_create_donor_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_donor_tables.py)
>
>     * Creates tables and views [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt), [donor_report_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/2_donor_report1.txt), [donor_total_doses](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/4_donor_total_doses.txt), [historical_donations](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1a_create_historical_donations.txt), [date_table](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1b_create_date_table.txt), [drug_class_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1c_create_drug_class_convert.txt), [donor_id_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1d_donor_id_finale.txt), and [view_donor_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/2_Create_Donor_Report/3_view_donor_report.txt)
>
> 3. [refresh_drop_ordering_tool_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_ordering_tool_tables.py)
>
>    * Drops table [distribution_receiving_destruction](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/1_create_distribution_receiving_destruction_8.4.21.txt) 
>
> 4. [refresh_create_ordering_tool_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_ordering_tool_tables.py)
>
>     * Creates tables and views [distribution_receiving_destruction](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/1_create_distribution_receiving_destruction_8.4.21.txt) and [view_ordering_tool](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/3_Create_Ordering_Tool/2_create_view_ordering_tool_8.16.21.txt)
>
> 5. [refresh_drop_scotts_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_scotts_tables.py)
>
>    * Drops tables [manufacturer_offers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/1_create_offers.txt), [scotts_db_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/2_create%20scotts_db_1.txt), [at_risk_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/5_at_risk_donors.txt), and [manufacturer_offers_past_year](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/6_mfg_offers_past_year.txt)
>
> 6. [refresh_create_scotts_table_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_scotts_table.py)
>
>    * Creates tables and views [manufacturer_offers](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/1_create_offers.txt), [scotts_db_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/2_create%20scotts_db_1.txt), [at_risk_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/5_at_risk_donors.txt), [manufacturer_offers_past_year](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/6_mfg_offers_past_year.txt), [view_target_list_products](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/4_view_target_list_products.txt),  and [view_scotts_db](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/4_Create_Scott_s_Dashboard/3_create_view_scotts_db.txt)
>
> 7. [refresh_create_pams_dashboard_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_pams_dashboard.py)
>
>    * Creates view [view_pams_db](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Supply%20Chain%20Pipeline/5_Create_Pam_s_Dashboard/view_pams_dashboard.txt)
>
