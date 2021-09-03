Views in this pipeline were used to create the customer reports in BigCommerce. Company_id is used for user authentication in BigCommerce and must be included in each view showing site specific information. 

# Views in Athena:
> [view_available_inventory](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_available_inventory.txt)
> * Creates table from [view_inventory_master](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Finale%20Inventory%20Pipeline/2_Create%20Table/3_create_view_inventory_master_8.16.21.txt) showing the quantity available to order for each NDC11.
> 
> [view_customer_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_customer_dashboard.txt)
>
> [view_ehope_dashboard](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_ehope_dashboard.txt)
>
> [view_insulin_donation_order](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_insulin_donation_order.txt)
>
> [view_orders_by_date](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_orders_by_date.txt)
>
> [view_short_dated_medication](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_short_dated_medication.txt)
>
> [view_summary_by_drug_report](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Customer%20Report%20Pipeline/view_summary_by_drug_report.txt)

# Lambdas
> [refresh_create_dashboard_views_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_dashboard_views.py)
> * Creates or replaces all views listed above. 

