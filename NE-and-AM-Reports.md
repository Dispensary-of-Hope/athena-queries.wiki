# Pipeline: NE & AM Reports

> **Schedule:** Nightly at ~22:05 CT  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`refresh_ne_and_am_dashboards_production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:refresh_ne_and_am_dashboards_production)  
> **Blast Radius:** 2 downstream views → 7 production dashboards  

## What it does

Builds tables and views for the Network Expansion and Account Management dashboards. Shows site and health system utilization including quarterly numbers, distribution history, and planned vs excess usage tracking.

Includes historical data from PowerBI (pre-2019) merged with current Athena data.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["quarterly_new + view_quarterly_numbers<br/><i>Quarterly utilization data</i>"]
        S1["site_info + sf_account + sf_user<br/><i>Site and account manager info</i>"]
        S2["orders_with_companyid<br/><i>Distribution data (2015+)</i>"]
        S3["view_inventory_master<br/><i>Current inventory</i>"]
        S4["donor_report_1 + regular_donors<br/><i>Donor info for eHope reports</i>"]
        S5["Historical PowerBI data<br/><i>s3://historical-data-powerbi/</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: AM_and_NE"]
        L1["2️⃣ CREATE: AM_and_NE_tables"]
        L2["3️⃣ CREATE: views_AM_and_NE"]
    end
    subgraph Output["✅ Output"]
        O0[["view_ne_exec_dashboard<br/>20 cols | 0 downstream"]]
        O1[["view_am_dashboard<br/>29 cols | 2 downstream"]]
        O2[["view_ehope_reports<br/>27 cols | 0 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["AM Dashboard"]
        D1["NE Exec Dashboard"]
        D2["NE Exec Single Site Totals"]
        D3["Pharmacy Services Dashboard"]
        D4["Planned Usage Tracking"]
        D5["Quarterly Number Review"]
        D99["+ 1 more"]
    end
    S0 & S1 & S2 & S3 & S4 & S5 --> L1
    L0 --> L1
    L1 --> L2
    L2 --> O0 & O1 & O2
    O2 --> D0
    O2 --> D1
    O2 --> D2
    O2 --> D3
    O2 --> D4
    O2 --> D5
    O2 --> D99
    style L0 fill:#E53935,color:#fff,stroke:#B71C1C
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L2 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O1 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style O2 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `quarterly_new + view_quarterly_numbers` | Quarterly utilization data | Quarterly Numbers pipeline (~20:05) |
| `site_info + sf_account + sf_user` | Site and account manager info | Salesforce pipeline (~22:30) |
| `orders_with_companyid` | Distribution data (2015+) | Sales Orders pipeline (~22:40) |
| `view_inventory_master` | Current inventory | Inventory Master pipeline (~22:47) |
| `donor_report_1 + regular_donors` | Donor info for eHope reports | Donor Tables pipeline (~22:51) |
| `Historical PowerBI data` | s3://historical-data-powerbi/ | Static file (pre-2019) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_AM_and_NE_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_AM_and_NE_production) | Drops ne_exec_db_totals and retired_and_active_sites |
| 2 | [`refresh_create_AM_and_NE_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_AM_and_NE_tables_production) | Creates tables + view_planned_usage_tracking_currently_in_stock |
| 3 | [`refresh_create_views_AM_and_NE_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_views_AM_and_NE_production) | Creates remaining views (NE exec, AM dashboard, eHope, etc.) |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `ne_exec_db_totals` | Table | 7 | Health system quarterly totals: first-year vs total utilization |
| `retired_and_active_sites` | Table | 20 | All sites including retired, with health system and account manager info |
| `historical_doses_wac_shipped` | Table | 8 | Pre-2019 doses/WAC from PowerBI export (static S3) |
| `historical_doses_wac_timestamp` | Table | 8 | Same as above with timestamps |
| `view_ne_exec_dashboard` | View | 20 | NE exec view: active sites, quarterly + distribution data |
| `view_am_dashboard` | View | 29 | AM dashboard: site distribution + quarterly numbers |
| `view_ehope_reports` | View | 27 | eHope site-specific quarterly and distribution data |

## Downstream impact

**Dashboards (7):** AM Dashboard, NE Exec Dashboard, NE Exec Single Site Totals, Pharmacy Services Dashboard, Planned Usage Tracking, Quarterly Number Review, eHope Reports

## ⚠️ Things you should know

- Pre-2019 data comes from a static PowerBI export — it's not refreshed nightly. Historical and current data are merged via UNION queries.
- view_ne_exec_dashboard shows **active sites only**. view_retired_active_sites includes retired.
- Planned vs Excess tracking labels Mylan products as "Planned" and non-Mylan as "Excess".
- Sites that joined after the 10th day of a quarter are excluded from view_missing_quarterly_numbers.

## If something goes wrong

### NE or AM dashboard shows wrong site data

1. Check CloudWatch → `refresh_create_AM_and_NE_tables_production` for errors
2. If quarterly numbers are wrong, check the Quarterly Numbers pipeline first (~20:05)
3. If site info is wrong, check the Salesforce pipeline (~22:30)
4. If distribution data is wrong, check Sales Orders pipeline (~22:40)

### ⚠️ Silent failure risk

These views depend on 5+ upstream pipelines. Any stale upstream data flows through silently.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: NE & AM Reports*