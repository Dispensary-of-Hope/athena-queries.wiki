# Pipeline: Inventory Master

> **Schedule:** Nightly at ~22:47 CT  
> **EventBridge Rule:** Part of nightly Athena chain  
> **Step Function:** [`Refresh_Finale_Inventory_Production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Inventory_Production)  
> **Blast Radius:** 55 downstream views → 20 production dashboards  

## What it does

Rebuilds the central inventory view that almost every dashboard depends on. It takes the raw Finale inventory export, joins it with Elsevier drug data, IQVIA target list data, SageMaker ML results, and donor information to produce a single denormalized view of everything currently in stock.

**This is the single most important pipeline in the system.** If it fails, most dashboards show stale inventory data.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Source Tables"]
        FI[finale_inventory<br/><i>Finale CSV export</i>]
        EL[view_elsevier_drugclass_convert<br/><i>Drug names, pricing, class</i>]
        IQ[iqvia_target_primary<br/><i>Priority P1–P4, primary status</i>]
        DN[donor_id_finale + regular_donors<br/><i>Lot-to-donor mapping</i>]
        XG[xgboost_pl_ndcs<br/><i>ML-predicted primary status</i>]
        PK[ncpdp_unit + package units<br/><i>Unit of measure lookups</i>]
    end

    subgraph Steps["⚡ Step Function"]
        S1["1️⃣ DROP<br/>refresh_drop_finale_<br/>inventory_table_production"]
        S2["2️⃣ CREATE TABLE<br/>refresh_create_finale_<br/>inventory_production"]
        S3["3️⃣ CREATE VIEW<br/>refresh_create_inventory_<br/>master_production"]
    end

    subgraph Output["✅ Output"]
        VIM[["🟢 view_inventory_master<br/>26 columns | 55 downstream views"]]
    end

    subgraph Dashboards["📊 20 Production Dashboards"]
        D1[Pharmacy Services]
        D2[DoH Dashboard]
        D3[Supply Chain]
        D4[AM Dashboard]
        D5[Customer Reports]
        D6[+ 15 more]
    end

    FI --> S2
    S1 --> S2 --> S3
    EL --> S3
    IQ --> S3
    DN --> S3
    XG --> S3
    PK --> S3
    S3 --> VIM
    VIM --> D1
    VIM --> D2
    VIM --> D3
    VIM --> D4
    VIM --> D5
    VIM --> D6

    style VIM fill:#2E7D32,color:#fff,stroke:#1B5E20
    style S1 fill:#E53935,color:#fff,stroke:#B71C1C
    style S2 fill:#1E88E5,color:#fff,stroke:#1565C0
    style S3 fill:#1E88E5,color:#fff,stroke:#1565C0
```

## Reads from

| Source Table | What it provides | Refreshed by |
|---|---|---|
| `finale_inventory` | Quantity on hand, lots, sublocation | This pipeline (step 2) — from Finale CSV export |
| `view_elsevier_drugclass_convert` | Drug name, WAC/AWP pricing, drug class, therapeutic class | Elsevier GSDD pipeline (weekly SFTP + crawler) |
| `iqvia_target_primary` | Priority (P1–P4), primary formulary status | Manual quarterly upload to `s3://iqviatables/` |
| `donor_id_finale` | Lot-to-donor mapping (which donor provided each lot) | Donor Tables pipeline (~22:51) |
| `regular_donors` | Donor name, type, planned/excess status | Donor Tables pipeline (~22:51) |
| `xgboost_pl_ndcs` | ML-predicted primary status from SageMaker model | SageMaker (periodic, not nightly) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_finale_inventory_table_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_finale_inventory_table_production) | Drops `finale_inventory` and `view_inventory_master` from Athena |
| 2 | [`refresh_create_finale_inventory_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_finale_inventory_production) | Recreates `finale_inventory` from Finale CSV at `s3://finale-reports-bucket-prod/Finale Inventory/` |
| 3 | [`refresh_create_inventory_master_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_inventory_master_production) | Builds `view_inventory_master` by joining `finale_inventory` with all source tables |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `finale_inventory` | Table | 8 | Raw inventory snapshot: NDC11, lot, quantity on hand, available to promise, sublocation |
| `view_inventory_master` | View | 26 | Enriched inventory: adds product name, pricing, drug class, priority, primary status, donor name, WAC |

## ⚠️ Things you should know

- Between step 1 (DROP) and step 3 (CREATE), `view_inventory_master` **does not exist**. Queries during this ~30-second window will fail with `TABLE_NOT_FOUND`.
- The view joins 12+ source tables. If any upstream table has a schema change, the CREATE in step 3 will fail and the view stays dropped until the SQL is updated.
- Priority values come from `iqvia_target_primary`, which is updated quarterly. New NDCs between quarterly updates won't have priority assigned.
- The `xgboost_primary` column uses ML predictions from SageMaker — may be stale if the model hasn't run recently.

## If something goes wrong

### Dashboard shows yesterday's inventory

1. Check CloudWatch → Lambda → `refresh_create_inventory_master_production` for errors or timeouts
2. If Lambda succeeded, check whether the Finale export is fresh: `s3://finale-reports-bucket-prod/Finale Inventory/`
3. If the file is stale, the issue is in the Finale export — not this pipeline
4. Check QuickSight dataset — SPICE refreshes daily at 23:59 CT

### Drug names or pricing are wrong but quantities look correct

1. The issue is in `view_elsevier_drugclass_convert`, not this pipeline
2. Check when Elsevier data was last refreshed (weekly SFTP)
3. Some NDCs only exist in `iqvia_target_primary` with limited drug info

### ⚠️ Silent failure risk

If an upstream table like `iqvia_target_primary` is stale but this Lambda succeeds, `view_inventory_master` rebuilds with old priority data. **No error is raised.** The weekly health report catches this by comparing rebuild timestamps.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Inventory Analytics*
