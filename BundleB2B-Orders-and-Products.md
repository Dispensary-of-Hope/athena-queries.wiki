# Pipeline: BundleB2B Orders and Products (LEGACY)

> **Schedule:** Inactive since 9/2/2021  
> **EventBridge Rule:** `None`  
> **Step Function:** [`None`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:None)  
> **Blast Radius:** 1 downstream views → 3 production dashboards  

## What it does

> ⚠️ **LEGACY PIPELINE — NOT IN USE SINCE 9/2/2021**

Was set up by WWT during initial system build to show orders and products from BigCommerce. These tables are not used in any internal or external reports. Retirement candidate.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["BigCommerce JSON exports<br/><i>s3://b3-order-data-csv/production/</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ No Lambda"]
    end
    subgraph Output["✅ Output"]
        O0[["products<br/>2 cols | 1 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["IT & Analytics"]
        D1["Pam's Dashboard"]
        D2["view_ehope_missing_products analysis"]
    end
    S0 --> L0
    L0 --> O0
    O0 --> D0
    O0 --> D1
    O0 --> D2
    style L0 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `BigCommerce JSON exports` | s3://b3-order-data-csv/production/ | WWT initial setup (2021) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`No Lambda`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/No Lambda) | Tables were created manually during initial setup |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `orders` | Table | 15 | BigCommerce orders (UNUSED) |
| `products` | Table | 2 | BigCommerce products (UNUSED) |

## Downstream impact

**Dashboards (3):** IT & Analytics, Pam's Dashboard, view_ehope_missing_products analysis

## ⚠️ Things you should know

- 🔴 **These tables are not used.** They are candidates for retirement.
- Originally created from JSON files converted to CSV by a Lambda.

## If something goes wrong

### N/A — not in use

1. These tables are not in use. If you're seeing references to them, they may be legacy artifacts.

### ⚠️ Silent failure risk

None — not consumed by anything.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: BigCommerce*