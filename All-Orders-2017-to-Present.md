> * All tables in this pipeline show both distribution/sales and receiving/purchase orders on or after 1/1/2017.
> * Fields listed in this table after 'insulin' are historical reference values and are not included in the new data. These fields will eventually be removed once no longer needed for reference.


Athena Tables:
* [orders_historical_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/1_create_orders_historical_finale.txt)
> * Creates table that merges historical files with a finale export **showing both distribution/sales and receiving/purchase orders** on or after 1/1/2017.
> * Fields listed in this table after 'insulin' are historical reference values and _are not included_ in the new data. These fields will eventually be removed once no longer needed for reference.
> * The finale export and historical files that create this table can be found in the S3 bucket - **s3://finale-reports-bucket-prod/Finale Overwrite/**. 
> * [Apache Hive OpenCSVSerDe](https://docs.aws.amazon.com/athena/latest/ug/csv-serde.html) was used to merge and parse the files in the S3 bucket and is part of the create table query in Athena. _All field types must be listed as strings when creating a table using [OpenCSVSerDe](https://docs.aws.amazon.com/athena/latest/ug/serde-about.html)._ 

* [orders_historical_finale_date](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/2_create_orders_historical_finale_date.txt)
> * Creates table from [orders_historical_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/1_create_orders_historical_finale.txt) that formats ship_date, receive_date, and expire_dt into strings that are able to be converted to timestamps.
> * Shows both distribution/sales and receiving/purchase orders on or after 1/1/2017.
> * Fields listed in this table after 'insulin' are historical reference values and are not included in the new data. These fields will eventually be removed once no longer needed for reference.

* [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt)
> * Creates table from [orders_historical_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/1_create_orders_historical_finale.txt) that formats ship_date, receive_date, and expire_dt into strings that are able to be converted to timestamps.


* [view_orders_finale_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/4_view_orders_finale_historical.txt)