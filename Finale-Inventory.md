# Pipeline: Inventory Master

> **Schedule:** Nightly at ~22:47 CT  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`Refresh_Finale_Inventory_Production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Inventory_Production)  
> **Blast Radius:** 55 downstream views → 20 production dashboards  

## What it does

Rebuilds the central inventory view that almost every dashboard depends on. Takes the raw Finale inventory export, joins it with Elsevier drug data, IQVIA target list, SageMaker ML results, and donor information.

**This is the single most important pipeline in the system.** 55 downstream views and 20 production dashboards depend on `view_inventory_master`.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["Finale inventory CSV<br/><i>s3://finale-reports-bucket-prod/Finale I</i>"]
        S1["view_elsevier_drugclass_convert<br/><i>Drug name, pricing, drug class</i>"]
        S2["iqvia_target_primary<br/><i>Priority (P1–P4), primary status</i>"]
        S3["donor_id_finale + regular_donors<br/><i>Lot-to-donor mapping, donor names</i>"]
        S4["xgboost_pl_ndcs<br/><i>ML-predicted primary status</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: finale_inventory_table"]
        L1["2️⃣ CREATE: finale_inventory"]
        L2["3️⃣ CREATE: inventory_master"]
    end
    subgraph Output["✅ Output"]
        O0[["view_inventory_master<br/>26 cols | 55 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["AM Dashboard"]
        D1["Charitable Formulary"]
        D2["Customer Reports"]
        D3["Destruction of Drugs"]
        D4["Distribution by Drug Class"]
        D5["DoH Dashboard"]
        D99["+ 2 more"]
    end
    S0 & S1 & S2 & S3 & S4 --> L1
    L0 --> L1
    L1 --> L2
    L2 --> O0
    O0 --> D0
    O0 --> D1
    O0 --> D2
    O0 --> D3
    O0 --> D4
    O0 --> D5
    O0 --> D99
    style L0 fill:#E53935,color:#fff,stroke:#B71C1C
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L2 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `Finale inventory CSV` | s3://finale-reports-bucket-prod/Finale Inventory/ | Finale nightly export |
| `view_elsevier_drugclass_convert` | Drug name, pricing, drug class | Elsevier GSDD pipeline |
| `iqvia_target_primary` | Priority (P1–P4), primary status | Manual quarterly upload |
| `donor_id_finale + regular_donors` | Lot-to-donor mapping, donor names | Donor Tables pipeline (~22:51) |
| `xgboost_pl_ndcs` | ML-predicted primary status | SageMaker (periodic) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_finale_inventory_table_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_finale_inventory_table_production) | Drops finale_inventory and view_inventory_master |
| 2 | [`refresh_create_finale_inventory_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_finale_inventory_production) | Recreates finale_inventory from Finale CSV |
| 3 | [`refresh_create_inventory_master_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_inventory_master_production) | Builds view_inventory_master by joining with Elsevier, IQVIA, SageMaker, and donor tables |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `finale_inventory` | Table | 8 | Raw inventory: NDC11, lot, qty on hand, available to promise, sublocation (8 cols) |
| `view_inventory_master` | View | 26 | Enriched inventory: product name, pricing, drug class, priority, primary, donor, WAC (26 cols) |

## Downstream impact

**Dashboards (20):** AM Dashboard, Charitable Formulary, Customer Reports, Destruction of Drugs, Distribution by Drug Class, DoH Dashboard, Donor Report, IT & Analytics, Insulin Tracker, Irregular Orders, NE Exec Dashboard, NE Exec Single Site Totals, NE_Customer_Reports, Ordering Tool, Pam's Dashboard, Pharmacy Services Dashboard, Product Data, Quarterly Number Review, Supply Chain Dashboard, eHope Reports

## ⚠️ Things you should know

- ⚠️ Between DROP and CREATE, view_inventory_master **does not exist**. Queries fail with TABLE_NOT_FOUND.
- Joins 12+ tables. Schema changes in any upstream table break the CREATE.
- NDC11 = National Drug Code. Lot_ID format: `Mfg: 12/31/2023 D357992A` (expiration + lot number).
- available_to_promise_units = qty on hand minus what's on order but not shipped.
- When view_inventory_master SQL is updated, also update: `daily-inventory-snapshot-production` and `refresh_create_inventory_master_production`.

## If something goes wrong

### Dashboard shows yesterday's inventory

1. Check CloudWatch → `refresh_create_inventory_master_production` for errors
2. Check Finale export: `s3://finale-reports-bucket-prod/Finale Inventory/`
3. Check QuickSight SPICE refresh (daily at 23:59 CT)

### ⚠️ Silent failure risk

Upstream table (e.g., iqvia_target_primary) stale but Lambda succeeds → rebuilds with old priority data. No error raised.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Inventory Analytics*