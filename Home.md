### Welcome to the DoH IT System Wiki!

This Wiki can be used to find documentation on each component of the new DoH IT system. Sections currently available include: Athena ETL Pipelines.

## FAQs
**Do views in Athena automatically refresh?**
> _Athena views refresh every time they are referenced. If the view is being referenced through a Quicksight refresh, then there is not a need to include the view in a refresh lambda. _

**Why are there discrepancies in Wholesale Acquisition Cost (WAC) values between the old and new systems?**
> _We use Elsevier Gold Standard as our source of medication attributes, WAC being one of those.  WAC is a value that changes over time as the price of that particular medication changes.  In our prior system, we were unable to dynamically update WAC as it's value changed over time, therefore in shipping manifests out of the prior system, there could be a WAC value out of date.  The new system dynamically updates the data coming from the Elsevier Gold Standard database.  So, the shipping manifest prior to launching with the new system reflects the out of date data with the up to date data once we launched with the new system.  Therefore the reports in the new system reflect up to date WAC values out of the Elsevier Gold Standard database._

**When the SQL for view_inventory_master is updated, which lambdas need to be updated?**
> daily-inventory-snapshot-production
>
> refresh_create_inventory_master_production

## Athena ETL Pipelines

The ETL Pipelines listed below include SQL queries, lambdas, and step functions that are used to create tables and views in AWS Athena. 

> 1. [Sales Orders 2015 to Present](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Sales-Orders-2015-to-Present)
>
>    * This pipeline shows **only distribution/sales orders** on or after 1/1/2015 and do not include receiving/purchase data. Fields listed in these tables after 'insulin' are historical reference values and **are not included** in the new data. These fields will eventually be removed once no longer needed for reference.
> 
> 2. [All Orders 2017 to Present](https://github.com/Dispensary-of-Hope/athena-queries/wiki/All-Orders-2017-to-Present)
>
>    * This pipeline shows **both distribution/sales and receiving/purchase orders** on or after 1/1/2017. Fields listed in these tables after 'insulin' are historical reference values and **are not included** in the new data. These fields will eventually be removed once no longer needed for reference.
>
> 3. [BundleB2B Orders and Products](https://github.com/Dispensary-of-Hope/athena-queries/wiki/BundleB2B-Orders-and-Products)
>
>    * This pipeline shows orders and products from BigCommerce. Workflows to pull this data were set up by WWT when building the initial system. As of 9/2/21, these tables are not being used in the internal or external reports.
>
> 4. [Finale Inventory](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Finale-Inventory)
>
>    * This pipeline references data from Finale Inventory. 
>
> 5. [IQVIA Target List Primary](https://github.com/Dispensary-of-Hope/athena-queries/wiki/IQVIA-Target-List-Primary)
>
>    * This pipeline combines product information of NDCs not found in Elsevier with IQVIA data mapped to the target list and charitable formulary. This pipeline is updated manually every quarter.
>
> 6. [Elsevier GSD](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Elsevier-GSD)
>
>     * This pipeline references [Elsevier Gold Standard](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/GSDD5_Overview.pdf) - a drug information database used primarily for product, package, pricing, and drug class information. It is the central source of drug information used in BigCommerce, AWS, and Finale Inventory. 
>
> 7. [Quarterly Numbers](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Quarterly-Numbers)
>
>    * This pipeline references both historical and new quarterly number data.
>
> 8. [Salesforce](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Salesforce) 
>
>    * This pipeline references Salesforce account, opportunity, contact, and user objects.
>
> 9. [Customer Reports](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Customer-Reports)
>
>    * This pipeline is used in generating the customer reports.
>
> 10. [Supply Chain](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Supply-Chain)
>
>     * This pipeline is primarily referenced in the supply chain reports which show donor activity and ordering trends.
>
> 
> 11. [NE and AM Reports](https://github.com/Dispensary-of-Hope/athena-queries/wiki/NE-and-AM-Reports)
>
>     * The tables and views in this pipeline show site and health system utilization. These are primarily referenced in the account management and network expansion reports.
> 
> 12. [Distribution](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Distribution)
>
>     * This pipeline shows data relevant to overall distribution of products.
>
> 13. [IT and Analytics](https://github.com/Dispensary-of-Hope/athena-queries/wiki/IT-and-Analytics)
>
>     * This pipeline is used to generate reports for monitoring and tracking data in the new IT system.
>




