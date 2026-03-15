# Pipeline: Customer Reports

> **Schedule:** Nightly at ~22:05 CT (views recreated by dashboard Lambda)  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`None (single Lambda)`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:None)  
> **Blast Radius:** 0 downstream views → 3 production dashboards  

## What it does

Creates views for customer-facing reports embedded in BigCommerce. `company_id` is required for user authentication — each site only sees their own data.

These are all **views** that read from tables built by other pipelines. The Lambda recreates them to pick up any SQL changes.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["view_inventory_master<br/><i>Current inventory for availability</i>"]
        S1["orders_with_companyid<br/><i>Distribution history with auth</i>"]
        S2["quarterly_new<br/><i>Quarterly utilization data</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ CREATE: dashboard_views"]
    end
    subgraph Output["✅ Output"]
        O0[["view_available_inventory<br/>12 cols | 0 downstream"]]
        O1[["view_customer_dashboard<br/>24 cols | 1 downstream"]]
        O2[["view_ehope_dashboard<br/>16 cols | 0 downstream"]]
        O3[["view_insulin_donation_order<br/>15 cols | 0 downstream"]]
        O4[["view_short_dated_medication<br/>7 cols | 0 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["AM Dashboard"]
        D1["Customer Reports"]
        D2["NE_Customer_Reports"]
    end
    S0 & S1 & S2 --> L0
    L0 --> O0 & O1 & O2 & O3 & O4
    O4 --> D0
    O4 --> D1
    O4 --> D2
    style L0 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O1 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O2 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O3 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O4 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `view_inventory_master` | Current inventory for availability | Inventory Master pipeline (~22:47) |
| `orders_with_companyid` | Distribution history with auth | Sales Orders pipeline (~22:40) |
| `quarterly_new` | Quarterly utilization data | Quarterly Numbers pipeline (~20:05) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_create_dashboard_views_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_dashboard_views_production) | Creates or replaces all 7 customer report views |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `view_available_inventory` | View | 12 | NDC-level available quantities from view_inventory_master |
| `view_customer_dashboard` | View | 24 | Site-specific product utilization from orders_with_companyid |
| `view_ehope_dashboard` | View | 16 | Monthly WAC vs quarterly utilization comparison |
| `view_insulin_donation_order` | View | 15 | Insulin utilization per account |
| `view_short_dated_medication` | View | 7 | Products expiring in 60–120 days |

## Downstream impact

**Dashboards (3):** AM Dashboard, Customer Reports, NE_Customer_Reports

## ⚠️ Things you should know

- All views include `company_id` for BigCommerce row-level security. Without it, users see all sites.
- view_short_dated_medication filters to 60–120 day expiration window. Products outside this range are excluded.
- view_insulin_donation_order filters on the `insulin` True/False field.

## If something goes wrong

### Customer report shows wrong data or no data for a site

1. Check if company_id matches the site's BigCommerce account
2. Check upstream pipelines: Inventory Master (~22:47) and Sales Orders (~22:40)
3. If insulin data is wrong, check the `insulin` field in orders_with_companyid

### ⚠️ Silent failure risk

Views are only as fresh as their upstream tables. If Inventory Master or Sales Orders fail, these views return stale data with no error.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Customer Reports*