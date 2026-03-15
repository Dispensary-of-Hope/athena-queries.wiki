# Pipeline: Quarterly Numbers

> **Schedule:** Nightly at ~20:05 CT  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`Quarterly_Numbers_Production_Data_Refresh`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Quarterly_Numbers_Production_Data_Refresh)  
> **Blast Radius:** 9 downstream views → 7 production dashboards  

## What it does

Merges historical and new quarterly number data. Quarterly numbers are 3 metrics reported by sites: **total unique patients, total 30-day fills, and total patient encounters** per quarter. Sites must submit by the 10th day after each quarter ends.

Historical data comes from a static S3 file; new data comes from the AWS RDS database populated by the BigCommerce quarterly number app.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["AWS RDS (quarterly numbers DB)<br/><i>New quarterly submissions from sites</i>"]
        S1["quarterly_historical<br/><i>Historical quarterly data (static)</i>"]
        S2["sf_account<br/><i>company_id for BigCommerce auth</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: quarterly_numbers"]
        L1["2️⃣ CREATE: quarterly_numbers"]
        L2["3️⃣ DROP: quarterly_new"]
        L3["4️⃣ CREATE: quarterly_new"]
        L4["5️⃣ CREATE: view_quarterly_numbers"]
    end
    subgraph Output["✅ Output"]
        O0[["view_quarterly_numbers<br/>11 cols | 9 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["AM Dashboard"]
        D1["Customer Reports"]
        D2["Donor Report"]
        D3["NE_Customer_Reports"]
        D4["Quarterly Number Review"]
        D5["Supply Chain Dashboard"]
        D99["+ 1 more"]
    end
    S0 & S1 & S2 --> L1
    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> O0
    O0 --> D0
    O0 --> D1
    O0 --> D2
    O0 --> D3
    O0 --> D4
    O0 --> D5
    O0 --> D99
    style L0 fill:#E53935,color:#fff,stroke:#B71C1C
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L2 fill:#E53935,color:#fff,stroke:#B71C1C
    style L3 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L4 fill:#1E88E5,color:#fff,stroke:#1565C0
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `AWS RDS (quarterly numbers DB)` | New quarterly submissions from sites | Real-time via BigCommerce app |
| `quarterly_historical` | Historical quarterly data (static) | Static table — s3://quarterlynumbershistorical/ |
| `sf_account` | company_id for BigCommerce auth | Salesforce pipeline (~22:30) |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_quarterly_numbers_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_quarterly_numbers_production) | Drops quarterly_numbers |
| 2 | [`refresh_create_quarterly_numbers_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_quarterly_numbers_production) | Recreates quarterly_numbers from RDS |
| 3 | [`refresh_drop_quarterly_new_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_quarterly_new_production) | Drops quarterly_new |
| 4 | [`refresh_create_quarterly_new_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_quarterly_new_production) | Recreates quarterly_new (union of historical + new) |
| 5 | [`refresh_create_view_quarterly_numbers_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_view_quarterly_numbers_production) | Creates view_quarterly_numbers with company_id |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `quarterly_numbers` | Table | 8 | New quarterly data from RDS database |
| `quarterly_new` | Table | 8 | Union of quarterly_historical (static) + quarterly_numbers (new) |
| `view_quarterly_numbers` | View | 11 | quarterly_new with company_id added for BigCommerce auth |

## Downstream impact

**Dashboards (7):** AM Dashboard, Customer Reports, Donor Report, NE_Customer_Reports, Quarterly Number Review, Supply Chain Dashboard, eHope Reports

## ⚠️ Things you should know

- quarterly_historical is a **static table** with no Lambda. It contains data formatted to match quarterly_numbers for the union.
- Sites must submit by the 10th day after quarter end. Data may be incomplete for ~10 days after each quarter.
- The RDS database is populated via the BigCommerce quarterly number app — not a direct Salesforce/Finale integration.

## If something goes wrong

### Quarterly numbers look wrong or incomplete

1. Check CloudWatch → `refresh_create_quarterly_new_production` for errors
2. Check if the RDS snapshot is current (the quarterly_numbers table reads from RDS)
3. If numbers are incomplete, check whether sites have submitted — there's a ~10 day submission window after quarter end

### ⚠️ Silent failure risk

If the RDS database has stale data (BigCommerce app issue), the Lambda succeeds but quarterly numbers are incomplete.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Quarterly Numbers*