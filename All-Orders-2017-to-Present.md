# Pipeline: All Orders 2017 to Present

> **Schedule:** Nightly at ~22:35 CT  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`Refresh_Finale_Orders_Production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Finale_Orders_Production)  
> **Blast Radius:** 16 downstream views → 11 production dashboards  

## What it does

Creates tables showing **both distribution/sales AND receiving/purchase orders** on or after 1/1/2017. This is the complete order history — used when you need both sides of the transaction.

Three intermediate tables progressively type-cast from raw strings to proper timestamps (required by OpenCSVSerDe).

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["Finale Overwrite export<br/><i>s3://finale-reports-bucket-prod/Finale O</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: finale_orders"]
        L1["2️⃣ CREATE: finale_orders_tables"]
        L2["3️⃣ CREATE: finale_orders_view"]
    end
    subgraph Output["✅ Output"]
        O0[["view_orders_finale_historical<br/>20 cols | 0 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["Charitable Formulary"]
        D1["Customer Reports"]
        D2["Destruction of Drugs"]
        D3["DoH Dashboard"]
        D4["NE Exec Dashboard"]
        D5["NE_Customer_Reports"]
        D99["+ 2 more"]
    end
    S0 --> L1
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
| `Finale Overwrite export` | s3://finale-reports-bucket-prod/Finale Overwrite/ | Finale nightly export |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_finale_orders_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_finale_orders_production) | Drops all 3 tables and 1 view |
| 2 | [`refresh_create_finale_orders_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_finale_orders_tables_production) | Recreates tables with progressive type-casting (string → formatted date → timestamp) |
| 3 | [`refresh_create_finale_orders_view_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_finale_orders_view_production) | Creates view_orders_finale_historical with total_units as bigint |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `orders_historical_finale` | Table | 21 | Raw orders — all strings via OpenCSVSerDe |
| `orders_historical_finale_date` | Table | 21 | Date fields reformatted for timestamp casting |
| `orders_historical_finale_timestamp` | Table | 21 | Proper timestamps. This is the table most views reference. |
| `view_orders_finale_historical` | View | 20 | Reference view with total_units as bigint |

## Downstream impact

**Dashboards (11):** Charitable Formulary, Customer Reports, Destruction of Drugs, DoH Dashboard, NE Exec Dashboard, NE_Customer_Reports, Pam's Dashboard, Pharmacy Services Dashboard, Product Data, Quarterly Number Review, Supply Chain Dashboard

## ⚠️ Things you should know

- Includes BOTH sales/distribution AND purchase/receiving orders. Filter on `type` to distinguish.
- Three intermediate tables exist because OpenCSVSerDe forces all fields to strings. Progressive casting is required.
- Fields after `insulin` are legacy — not populated in new data.
- `orders_historical_finale_timestamp` is the table most downstream views reference — not the raw table.

## If something goes wrong

### Order history is missing or dates look wrong

1. Check CloudWatch → `refresh_create_finale_orders_tables_production`
2. Check S3: `s3://finale-reports-bucket-prod/Finale Overwrite/`
3. Date casting failures usually mean malformed dates in the Finale export

### ⚠️ Silent failure risk

Same as Sales Orders — stale Finale file produces successful rebuild with old data.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Finale / Orders*