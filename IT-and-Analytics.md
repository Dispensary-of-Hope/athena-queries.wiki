# Pipeline: IT & Analytics

> **Schedule:** Periodic  
> **EventBridge Rule:** `TBD`  
> **Step Function:** [`None (standalone Lambdas)`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:None)  
> **Blast Radius:** 0 downstream views → 1 production dashboards  

## What it does

Monitors data quality in the BigCommerce store by identifying products with missing drug class assignments. Products without drug classes don't appear in the eHope store.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["BigCommerce product export<br/><i>s3://bigcommerce-products-production/</i>"]
        S1["finale_inventory<br/><i>Current inventory NDCs</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ get-BigCommerce-missing-drug-class-production"]
        L1["2️⃣ refresh_it_and_analytics_dashboard"]
    end
    subgraph Output["✅ Output"]
        O0[["view_missing_drugclass<br/>4 cols | 0 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["IT & Analytics"]
    end
    S0 & S1 --> L0
    L0 --> L1
    L1 --> O0
    O0 --> D0
    style L0 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `BigCommerce product export` | s3://bigcommerce-products-production/ | Lambda: get-BigCommerce-missing-drug-class-production |
| `finale_inventory` | Current inventory NDCs | Inventory Master pipeline (~22:47) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`get-BigCommerce-missing-drug-class-production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/get-BigCommerce-missing-drug-class-production) | Exports BigCommerce products with missing drug classes to S3 |
| 2 | [`refresh_it_and_analytics_dashboard_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_it_and_analytics_dashboard_production) | Drops and recreates Athena table + view |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `missing_drugclass_bigcommerce` | Table | 3 | NDCs with missing drug classes in BigCommerce |
| `view_missing_drugclass` | View | 4 | NDCs missing drug classes in both Finale and BigCommerce |

## Downstream impact

**Dashboards (1):** IT & Analytics

## ⚠️ Things you should know

- Products without assigned drug classes will NOT appear in the BigCommerce store. They need manual drug class assignment.

## If something goes wrong

### Products not showing in eHope store

1. Query view_missing_drugclass to check if the product is flagged
2. If flagged, manually assign the drug class in BigCommerce

### ⚠️ Silent failure risk

If the BigCommerce export Lambda fails, the missing drug class report is stale.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Other*