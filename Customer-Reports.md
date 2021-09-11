Views in this pipeline were used to create the customer reports. Company_id is used for user authentication in BigCommerce and must be included when showing site specific information. 

## Athena ERD & ETL Pipeline Overview
<p align="left">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Customer_reports_ERD.png?raw=true" width=900">
<p align="center">
<img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Customer_Reports.png?raw=true" width="500">
 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Views in Athena
> [view_available_inventory](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_available_inventory.txt)
> * Creates table from [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) showing the quantity available to order for each NDC11.
> 
> [view_customer_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_customer_dashboard.txt)
> * Creates table from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt) showing account specific product utilization.
>
> [view_ehope_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_ehope_dashboard.txt)
> * Creates table from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt) and [quarterly_new](https://github.com/Dispensary-of-Hope/athena-queries/blob/7e981df4965ded2b6bb8ac617307a6dda97b030a/Quarterly%20Numbers/2_Create%20Table/2_prod_create_quarterly_new.txt) that compares monthly WAC value to quarterly number utilization.
>
> [view_insulin_donation_order](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_insulin_donation_order.txt)
> * Creates table from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt) showing insulin utilization per account.
>
>     * The insulin True/False field was used to filter to only insulin products.
>
> [view_orders_by_date](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_orders_by_date.txt)
> * Creates table from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt) showing the number of NDCs each site ordered by date.
>
> [view_short_dated_medication](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_short_dated_medication.txt)
> * Creates table from [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) showing products that are in stock with expiration dates between 60 and 120 days. 
>
> [view_summary_by_drug_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_summary_by_drug_report.txt)
> * Creates table from [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt) showing product utilization by NDC and account. 

## Lambdas
> [refresh_create_dashboard_views_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_dashboard_views.py)
> * Creates or replaces all views listed above. 

