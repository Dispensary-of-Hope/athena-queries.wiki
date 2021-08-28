

Athena Tables:
* [orders_historical_finale](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/1_create_orders_historical_finale.txt)
>-- part of all orders 2017 to present pipeline
-- creates table that merges distribution/receiving finale export with historical distribution/receiving
-- historical data excludes everything prior to Jan 2017
-- all fields after insulin are from historical data only and should only be used for reference
-- fields after insulin are not found in the finale export, these may be removed eventually
* [orders_historical_finale_date](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/2_create_orders_historical_finale_date.txt)
* [orders_historical_finale_timestamp](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/3_create_orders_historical_finale_timestamp.txt)
* [view_orders_finale_historical](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/All%20Orders%202017%20to%20Present%20Pipeline/2_Create%20Table/4_view_orders_finale_historical.txt)