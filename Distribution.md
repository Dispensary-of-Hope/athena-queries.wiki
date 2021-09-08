The tables and views in this pipeline show data relevant to overall distribution of products.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Distribution.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
> [YoY_units](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Distribution%20Pipeline/2_Create_Table/2_create_YoY_units.txt)
> * Creates table that shows a year-over-year comparison of package units distributed vs. received. 
>
>     * Values from this table are used in calculating year-over-year % growth. 
>
> [view_irregular_orders](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Distribution%20Pipeline/3_Create_or_Replace_Views/3_create_view_irregular_orders.txt)
> * Creates table that shows orders for products with low on hand % of par levels.
>
>     * On hand % of par level represent the total on hand amount compared to the past 6 months of distribution.
>
> [view_destruction](https://github.com/Dispensary-of-Hope/athena-queries/blob/7e981df4965ded2b6bb8ac617307a6dda97b030a/Distribution%20Pipeline/3_Create_or_Replace_Views/4_create_view_destruction.txt)
> * Creates table that compares products distributed to products destroyed.
>
> [view_hazardous_drugs](https://github.com/Dispensary-of-Hope/athena-queries/blob/7e981df4965ded2b6bb8ac617307a6dda97b030a/Distribution%20Pipeline/3_Create_or_Replace_Views/5_create_view_hazardous_drugs.txt)
> * Creates table that compares distribution, receiving, destruction, and in stock amounts to hazardous NDCs in Elsevier.
>
>     * A product is considered hazardous if the p_code, u_code, f_code, or k_code is populated.

## Lambdas
> [refresh_distribution_production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_distribution_production?tab=code)
> * Drops and Creates tables and views listed above