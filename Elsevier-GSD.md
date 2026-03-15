# Pipeline: Elsevier GSDD

> **Schedule:** Periodic (weekly SFTP + manual)  
> **EventBridge Rule:** `Glue crawler + Step Function`  
> **Step Function:** [`Refresh_Elsevier_Tables_Production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Refresh_Elsevier_Tables_Production)  
> **Blast Radius:** 24 downstream views → 15 production dashboards  

## What it does

[Elsevier Gold Standard](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/GSDD5_Overview.pdf) is the central drug information database used across BigCommerce, AWS, and Finale. Provides NDC product data, package info, WAC/AWP pricing, and drug class hierarchies.

13 raw reference tables are loaded via Glue crawler, then a 3-step pipeline builds the final `view_elsevier_drugclass_convert` used by almost every other pipeline.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["Elsevier SFTP exports<br/><i>s3://elsevier-exports/exports-folder/</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: elsevier_tables"]
        L1["2️⃣ CREATE: elsevier_tables"]
        L2["3️⃣ CREATE: elsevier_views"]
    end
    subgraph Output["✅ Output"]
        O0[["view_elsevier_drugclass_convert<br/>15 cols | 16 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["Charitable Formulary"]
        D1["Customer Reports"]
        D2["Destruction of Drugs"]
        D3["DoH Dashboard"]
        D4["IT & Analytics"]
        D5["Insulin Tracker"]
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
| `Elsevier SFTP exports` | s3://elsevier-exports/exports-folder/ | Weekly SFTP from Elsevier |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_elsevier_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_elsevier_tables_production) | Drops all Elsevier tables |
| 2 | [`refresh_create_elsevier_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_elsevier_tables_production) | Recreates 13 raw tables + 2 intermediate tables from S3 |
| 3 | [`refresh_create_elsevier_views_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_elsevier_views_production) | Creates view_elsevier_drugclass_convert |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `view_elsevier_drugclass_convert` | View | 15 | Final denormalized drug info: product name, NDC, pricing, drug class, manufacturer (16 downstream views) |
| `product` | Table | 22 | Product-level data: name, manufacturer, form, strength |
| `package` | Table | 30 | NDC11-level package data: size, units, pricing keys |

## Downstream impact

**Dashboards (15):** Charitable Formulary, Customer Reports, Destruction of Drugs, DoH Dashboard, IT & Analytics, Insulin Tracker, NE Exec Dashboard, NE_Customer_Reports, Ordering Tool, Pam's Dashboard, Pharmacy Services Dashboard, Product Data, Quarterly Number Review, Supply Chain Dashboard, eHope Reports

## ⚠️ Things you should know

- Drug class hierarchy has 6 tiers requiring recursive joins. `view_elsevier_drugclass_convert` resolves this into a flat structure.
- An array aggregation combines multiple drug classes per NDC into one value to prevent duplicates.
- NDCs that are off the market are excluded from the final view (filtered on offmarketdate).
- DoH uses WAC (Wholesale Acquisition Cost) for most reporting — not AWP.
- See the [Elsevier Product ERD](https://github.com/Dispensary-of-Hope/doh-documentation/blob/c2762742574326ed641cac29fdb657b27ceb4d61/Elsevier/ServiceAPI-Docs/ERDs/Product_Export_Flat_File.pdf) for join details.

## If something goes wrong

### Drug names, pricing, or drug classes are wrong

1. Check when the SFTP last delivered: `s3://elsevier-exports/exports-folder/`
2. Check CloudWatch → `refresh_create_elsevier_views_production`
3. If a specific NDC is missing, check whether it's off-market (offmarketdate populated in product table)

### ⚠️ Silent failure risk

If the weekly SFTP doesn't deliver new files, the Lambda rebuilds from stale S3 data. No error raised — pricing will be outdated.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Elsevier GSDD*