Queries in this pipeline are central to most reports.


Tables in Athena:

* [orders_2015_to_present](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/1_create_orders_2015_to_present.txt)
> Creates table that merges historical files with a finale export showing **only** distribution/sales orders. Receiving/purchase data is not included in this dataset and data prior to 1/1/2015 has been excluded. 

> Fields listed in this table after 'insulin' are historical reference values and are not included in the new data. These fields will eventually be removed once no longer needed for reference.

* [orders_with_companyid](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/Sales%20Orders%202015%20to%20Present/2_Create%20Table/2_orders_with_companyid.txt)
>  Creates table that pulls in all sales orders from orders_2015_to_present and adds in company_id by joining on site_Id. Site_id is the field used to join because it is the only id available in the finale export. Company_id was added to the table because it is used for user authentication when viewing the Quicksight reports in Bigcommerce.