# Pipeline: Distribution

> **Schedule:** Nightly (part of chain)  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`refresh_distribution_production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:refresh_distribution_production)  
> **Blast Radius:** 1 downstream views → 3 production dashboards  

## What it does

Creates tables and views showing overall product distribution metrics: year-over-year comparisons, irregular orders, drug destruction tracking, and hazardous drug monitoring.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["orders_with_companyid<br/><i>Distribution history</i>"]
        S1["view_inventory_master<br/><i>Current inventory + par levels</i>"]
        S2["product_ingredient_hazardous_waste_code<br/><i>Hazardous drug codes</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ refresh_distribution"]
    end
    subgraph Output["✅ Output"]
        O0[["view_irregular_orders<br/>11 cols | 1 downstream"]]
        O1[["view_destruction<br/>8 cols | 0 downstream"]]
        O2[["view_hazardous_drugs<br/>11 cols | 0 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["Destruction of Drugs"]
        D1["DoH Dashboard"]
        D2["Irregular Orders"]
    end
    S0 & S1 & S2 --> L0
    L0 --> O0 & O1 & O2
    O2 --> D0
    O2 --> D1
    O2 --> D2
    style L0 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O1 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O2 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `orders_with_companyid` | Distribution history | Sales Orders pipeline (~22:40) |
| `view_inventory_master` | Current inventory + par levels | Inventory Master pipeline (~22:47) |
| `product_ingredient_hazardous_waste_code` | Hazardous drug codes | Elsevier GSDD pipeline |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_distribution_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_distribution_production) | Drops and recreates all tables and views |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `yoy_units` | Table | 6 | Year-over-year package units distributed vs received |
| `view_irregular_orders` | View | 11 | Orders for products with low on-hand % of par levels |
| `view_destruction` | View | 8 | Products distributed vs destroyed comparison |
| `view_hazardous_drugs` | View | 11 | Distribution/receiving/destruction/stock for hazardous NDCs |

## Downstream impact

**Dashboards (3):** Destruction of Drugs, DoH Dashboard, Irregular Orders

## ⚠️ Things you should know

- A product is hazardous if p_code, u_code, f_code, or k_code is populated in the Elsevier table.
- On-hand % of par level = current stock compared to past 6 months of distribution.

## If something goes wrong

### Distribution numbers look wrong

1. Check CloudWatch → `refresh_distribution_production`
2. Check upstream: Sales Orders (~22:40) and Inventory Master (~22:47)

### ⚠️ Silent failure risk

Depends on multiple upstream pipelines completing first.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Distribution*