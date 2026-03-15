# Pipeline: Sales Orders 2015 to Present

> **Schedule:** Nightly at ~22:40 CT  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`Refresh_Orders_Tables_Production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Order_Tables_Production)  
> **Blast Radius:** 21 downstream views → 10 production dashboards  

## What it does

Creates tables showing **distribution/sales orders only** on or after 1/1/2015. Does not include receiving/purchase data. This is the foundation for most site-level distribution analytics.

`orders_with_companyid` adds `company_id` from Salesforce for BigCommerce user authentication in embedded QuickSight reports.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["Finale Orders Export<br/><i>s3://finale-reports-bucket-prod/Finale O</i>"]
        S1["sf_account<br/><i>company_id via site_id join</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: sales_order_tables"]
        L1["2️⃣ CREATE: sales_orders_tables"]
    end
    subgraph Output["✅ Output"]
        O0[["orders_with_companyid<br/>29 cols | 21 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["AM Dashboard"]
        D1["Customer Reports"]
        D2["DoH Dashboard"]
        D3["Irregular Orders"]
        D4["NE Exec Dashboard"]
        D5["NE Exec Single Site Totals"]
        D99["+ 2 more"]
    end
    S0 & S1 --> L1
    L0 --> L1
    L1 --> O0
    O0 --> D0
    O0 --> D1
    O0 --> D2
    O0 --> D3
    O0 --> D4
    O0 --> D5
    O0 --> D99
    style L0 fill:#E53935,color:#fff,stroke:#B71C1C
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `Finale Orders Export` | s3://finale-reports-bucket-prod/Finale Orders Export/ | Finale nightly export |
| `sf_account` | company_id via site_id join | Salesforce pipeline (~22:30) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_sales_order_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_sales_order_tables_production) | Drops orders_2015_to_present and orders_with_companyid |
| 2 | [`refresh_create_sales_orders_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_sales_orders_tables_production) | Recreates both tables from Finale CSV + sf_account join |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `orders_2015_to_present` | Table | 29 | Raw sales orders merged from historical files + Finale export. All strings (OpenCSVSerDe). |
| `orders_with_companyid` | Table | 29 | Sales orders with company_id added for BigCommerce auth. Proper type-casting applied. |

## Downstream impact

**Dashboards (10):** AM Dashboard, Customer Reports, DoH Dashboard, Irregular Orders, NE Exec Dashboard, NE Exec Single Site Totals, NE_Customer_Reports, Pharmacy Services Dashboard, Quarterly Number Review, Supply Chain Dashboard

## ⚠️ Things you should know

- All fields in orders_2015_to_present are **strings** (OpenCSVSerDe). orders_with_companyid casts to proper types.
- site_id is the join key because it's the only ID in the Finale export. company_id is needed for BigCommerce QuickSight embedding.
- Fields after `insulin` are legacy reference values being phased out — not populated in new data.

## If something goes wrong

### Distribution numbers look wrong or orders are missing

1. Check CloudWatch → `refresh_create_sales_orders_tables_production`
2. Verify Finale export: `s3://finale-reports-bucket-prod/Finale Orders Export/`
3. If company_id is NULL, check whether site_id matches sf_account.site_id_formatted__c

### ⚠️ Silent failure risk

Stale Finale export file → Lambda succeeds with old data. Check S3 file timestamp.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Finale / Orders*