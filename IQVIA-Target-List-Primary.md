[IQVIA SMART NSP - US Edition](https://github.com/Dispensary-of-Hope/doh-documentation/blob/745040f1fa19f4831172c2e3183b025a70ad6b6a/IQVIA%20Documentation/SMART%20US%20Edition%20UserGuide_2019.pdf) is a database showing manufacturer sales for each NDC currently on the market. Tables in this pipeline combine product information of NDCs not found in Elsevier with IQVIA data mapped to the target list and charitable formulary. This pipeline is updated manually every quarter.

## Athena ETL Overview

<p align="center">
 <img src="https://github.com/Dispensary-of-Hope/athena-queries/blob/main/Athena%20ETL%20LucidChart/IQVIA_Target_Primary.png?raw=true" width="600">
<b> 
<p align="center">
See more details in <a href="https://lucid.app/lucidchart/invitations/accept/inv_e47d9283-3b02-45b9-92c4-8784133cad51">Lucidchart</a> 
</b><br>
</p>

## Tables in Athena
> [iqvia_target_primary](https://github.com/Dispensary-of-Hope/athena-queries/blob/205157ed77a42d5fd4acee3faf67b85e348595a2/IQVIA%20Target%20Primary%20Pipeline/2_Create%20Table/create_iqvia_target_primary.txt)
>
> * Creates table that merges all files found in the S3 bucket - **[s3://iqviatable/target_primary_lists/](https://s3.console.aws.amazon.com/s3/buckets/iqviatables?region=us-east-1&prefix=target_primary_lists/&showversions=false)**. 
>
>    * The [IQVIA Target Primary](https://s3.console.aws.amazon.com/s3/object/iqviatables?region=us-east-1&prefix=target_primary_lists/IQVIA_target_primary_8.5.21.csv) file shows primary status and target list priority for all NDCs on the market. 
>
>    * The [IQVIA Additional Products](https://s3.console.aws.amazon.com/s3/object/iqviatables?region=us-east-1&prefix=target_primary_lists/IQVIA_Additional_Products_8.5.21.csv) file shows product information for NDCs that do not exist in Elsevier. 
>
>    * The field **target_list_product** represents each unique item found on the target list regardless of brand/generic status or dosage form (tablet vs. capsule). This value is mapped in the IQVIA portal.
>
>    * The field **priority** refers to the importance of each product in sourcing as determined by the target list (P1 > P3 > P3). This value is mapped to show each target list NDC on the market in the IQVIA portal.
>
>    * The field **primary** refers to the consistency of donations. If a product is primary on the charitable formulary, then this field value will be listed as "yes". This value is manually added to the IQVIA export.
>
>    * _No lambdas exist for this pipeline. It is manually updated every quarter._
> 
>

