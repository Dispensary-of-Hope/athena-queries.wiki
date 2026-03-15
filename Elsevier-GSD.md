[Elsevier Gold Standard](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/GSDD5_Overview.pdf) is a drug information database referenced primarily for product, package, pricing, and drug class information. It is the central source of drug information used in BigCommerce, AWS, and Finale Inventory. 

See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) and [Elsevier Product API](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/API_Docs/GSDD5_API_ProductPkgListDetail.pdf) for more details.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/Elsevier_GSD.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables & Views in Athena
**Creates tables found in S3 bucket - **[s3://elsevier-exports/exports-folder/](https://s3.console.aws.amazon.com/s3/buckets/elsevier-exports?region=us-east-1&prefix=exports-folder/&showversions=false)****
> [brand_generic_status](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/1_create_brand_generic_status.txt)
> * Creates table that shows whether a product is a brand or generic medication.
>
>     * Brandgenericstatusid can be joined to the same field in the [product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/8_create_product.txt) table.
>
> [company](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/2_Create_company.txt)
> * Creates table with companyid for each manufacturer. 
>
>     * Companyid can be joined to marketerid in the [product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/8_create_product.txt) table.
>
>     * This table is available for reference and not currently used in reporting. The manufacturer name for most reports will come from [regular_donors](https://github.com/Dispensary-of-Hope/athena-queries/blob/7e981df4965ded2b6bb8ac617307a6dda97b030a/Supply%20Chain%20Pipeline/2_Create_Donor_Report/1e_create_regular_donors.txt) by joining on donor_id.
>
>[ncpdp_unit](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/3_Create_ncpdp_unit.txt)
> * Creates table that shows the unit value for each product (gm = gram, mL = milliliter, ea = each).  
>
>     * Ncpdp_unit can be joined to ncpdpbillingunitid in the [package](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/4_Create_package.txt) table.
>
> [package](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/4_Create_package.txt)
> * Creates table that shows all package information for each product by NDC11.
>
>     * Productid can be joined to the same field in the [product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/8_create_product.txt) table.
>
> [package_ssms](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/5_Create_package_ssms.txt)
> * Creates a bridge table that links product and package information to drug class data through the specificproductid field
>
>     * Packageid can be joined to the same field in the [package](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/4_Create_package.txt) table.
>
>     * See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for details on how to join to specificproductid.
>
> [price_type](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/6_create_price_type.txt)
> * Creates a table that shows various drug pricing models and each associated pricetypeid.
>
>     * DoH uses the Wholesale Acquisition Cost (WAC) in most reporting.
>
>     * Pricetypeid can be joined to the same field in the [price_year](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/7_Create_price_year.txt) table.
>
> [price_year](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/7_Create_price_year.txt)
> * Creates a table that shows the package price associated with each pricetypeid.
>
>     * Packageid can be joined to the same field in the [package](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/4_Create_package.txt) table.
>
> [product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/8_create_product.txt)
> * Creates table that shows all product information for each productid.
>
>     * This table includes drugs that are off the market as designated by the offmarketdate field value.
>
>     * Productid can be joined to the same field in the [package](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/4_Create_package.txt) table.
>
> [product_ssms](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/9_create_product_ssms.txt)
> * Creates a bridge table that links product and package information to drug class data through the specificproductid field
>
>     * Productid can be joined to the same field in the [product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/8_create_product.txt) table.
>
>     * See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for details on how to join to specificproductid.
>
> [therapeutic_concept](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/10_create_therapeutic_concept.txt)
> * Creates table that shows all drug classes and therapeuticconceptid combinations.
>     * Therapeuticconceptid can be joined to the same field in [therapeutic_concept_tree_denorm](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/12_create_therapeutic_concept_tree_denorm.txt). 
>
>     * There are 6 tiers of drug classes and recursive joining is necessary to accurately pull each tier. 
>
>     * See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for details on how to join.
>
> [therapeutic_concept_tree](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/11_create_therapeutic_concept_tree.txt)
> * Bridge table used to link specific product information to drug class.
>
>     * See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for details on how to join.
>
> [therapeutic_concept_tree_denorm](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/12_create_therapeutic_concept_tree_denorm.txt)
> * Creates table that shows therapeuticconceptid values for each drug class tier. 
>
>     * There are 6 tiers of drug classes and recursive joining is necessary to accurately pull each tier. 
>
>     * See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for details on how to join.
>
> [therapeutic_concept_tree_specific_product](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/13_create_therapeutic_concept_tree_specific_product.txt)
> * Bridge table used to link specific product information to drug class. 
>
>     * See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for details on how to join.

**Creates a series of tables and views that show product, package, pricing, and drug class information.**
> [elsevier_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/14_prod_elsevier_1_8.4.21.txt)
> * Creates first table in pipeline pulling all relevant drug information from Elsevier.
>
> [elsevier_2_aggregate_drugclass](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/15_prod_elsevier_2_aggregate_drugclass_8.4.21.txt)
> * Creates table from [elsevier_1](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/14_prod_elsevier_1_8.4.21.txt)
>
>     * An array is used to combines multiple drug classes per NDC into one value. This prevent duplicates for NDCs that fall under multiple drug class categories.
>
>     * This table excludes NDCs that are off the market.
>
> [view_elsevier_drugclass_convert](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/16_prod_elsevier_3_drugclass_convert_8.4.21.txt)
> * Creates view from [elsevier_2_aggregate_drugclass](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Elsevier%20GSD%20Pipeline/2_Create%20Table/15_prod_elsevier_2_aggregate_drugclass_8.4.21.txt).
>
>     * The drug class convert table is used to map each drug class array back to one drug class per NDC.


## Step Functions & Lambdas

**Step function [Refresh_Elsevier_Tables_Production](https://console.aws.amazon.com/lambda/home?region=us-east-1#/stepfunctions/statemachine/Refresh_Elsevier_Tables_Production) runs in the order below:**
> 1. [refresh_drop_elsevier_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_drop_elsevier_tables.py) 
>
>    * Drops all tables listed above
>
> 2. [refresh_create_elsevier_tables_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_elsevier_tables.py)
>
>    * Creates all tables listed above
>
> 3. [refresh_create_elsevier_views_production](https://github.com/Dispensary-of-Hope/aws-lambdas/blob/419c83fe4f4bb1d4ac1c4d9ed82c840ffa739911/etl-lambdas/refresh_create_elsevier_views.py)
>    * Creates all views listed above
>
