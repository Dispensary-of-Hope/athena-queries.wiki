# Pipeline: Salesforce

> **Schedule:** Nightly at ~22:30 CT  
> **EventBridge Rule:** `Part of nightly Athena chain`  
> **Step Function:** [`refresh_salesforce_data_production`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:refresh_salesforce_data_production)  
> **Blast Radius:** 49 downstream views → 17 production dashboards  

## What it does

Exports six Salesforce objects (accounts, opportunities, contacts, users, cases, medication requests) to Athena, then builds a curated `site_info` table with the fields dashboards actually need. This is the foundation for almost all site-level and health-system-level reporting.

Skyvia pulls fields directly from Salesforce objects and stores them in S3 as CSV files. A cleanup Lambda corrects parsing errors before the tables are created.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["Salesforce Account export<br/><i>s3://salesforceobjectexport/Account_clea</i>"]
        S1["Salesforce Opportunity export<br/><i>s3://salesforceobjectexport/Opportunity_</i>"]
        S2["Salesforce Contact export<br/><i>s3://salesforceobjectexport/Contact_clea</i>"]
        S3["Salesforce User export<br/><i>s3://salesforceobjectexport/User_clean/</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ DROP: salesforce_tables"]
        L1["2️⃣ salesforce-object-python-cleanup"]
        L2["3️⃣ CREATE: salesforce_tables"]
    end
    subgraph Output["✅ Output"]
        O0[["sf_med_requests<br/>9 cols | 0 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["AM Dashboard"]
        D1["Customer Reports"]
        D2["DoH Dashboard"]
        D3["Donor Report"]
        D4["IQVIA Target List Dashboard"]
        D5["Insulin Tracker"]
        D99["+ 2 more"]
    end
    S0 & S1 & S2 & S3 --> L1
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
| `Salesforce Account export` | s3://salesforceobjectexport/Account_clean/ | Skyvia nightly sync |
| `Salesforce Opportunity export` | s3://salesforceobjectexport/Opportunity_clean/ | Skyvia nightly sync |
| `Salesforce Contact export` | s3://salesforceobjectexport/Contact_clean/ | Skyvia nightly sync |
| `Salesforce User export` | s3://salesforceobjectexport/User_clean/ | Skyvia nightly sync |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`refresh_drop_salesforce_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_drop_salesforce_tables_production) | Drops all 7 Salesforce tables |
| 2 | [`salesforce-object-python-cleanup`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/salesforce-object-python-cleanup) | Cleans CSV parsing errors in Salesforce export files (commas inside text fields, etc.) |
| 3 | [`refresh_create_salesforce_tables_production`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/refresh_create_salesforce_tables_production) | Recreates all 7 tables from cleaned CSV files |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `sf_account` | Table | 98 | All Salesforce accounts: sites, health systems, donors, manufacturers (98 cols, 34 downstream views) |
| `site_info` | Table | 32 | Curated subset of sf_account with only site-relevant fields (32 cols, 17 downstream views) |
| `sf_opportunity` | Table | 103 | Contracts, renewals, subscription fees. Join to sf_account on accountid = id. |
| `sf_user` | Table | 59 | Salesforce users (account managers). Join to sf_account via ownerid. |
| `sf_contact` | Table | 78 | Site contacts: pharmacists, license info, NPI, DEA. |
| `sf_cases` | Table | 44 | Compliance cases and order errors. Currently orphaned. |
| `sf_med_requests` | Table | 9 | Medication requests from sites. Currently orphaned. |

## Downstream impact

**Dashboards (17):** AM Dashboard, Customer Reports, DoH Dashboard, Donor Report, IQVIA Target List Dashboard, Insulin Tracker, Irregular Orders, NE Exec Dashboard, NE Exec Single Site Totals, NE_Customer_Reports, Pam's Dashboard, Pharmacy Services Dashboard, Planned Usage Tracking, Product Data, Quarterly Number Review, Supply Chain Dashboard, eHope Reports

## ⚠️ Things you should know

- The ID field in sf_account is shared across sites, health systems, donors, and manufacturers. Filter on `account_record_type_text__c` to distinguish them.
- Active sites: `account_record_type_text__c = 'Active Access Site'` AND `type = 'Active'`
- `health_system__c` is a self-referencing FK — it points to another row's ID in the same table. Getting the health system name requires a self-join.
- Fields ending in `__c` are custom Salesforce fields created by DoH.
- The `amount` field in sf_opportunity has multiple active/retired records per account — filter by stage before aggregating.
- sf_cases and sf_med_requests are rebuilt nightly but not consumed by any dashboard. Retirement candidates.

## If something goes wrong

### Site names, account managers, or health system info looks wrong

1. Check CloudWatch → `salesforce-object-python-cleanup` for parsing errors
2. Check raw export: `s3://salesforceobjectexport/Account_clean/`
3. Common issue: commas inside address fields break CSV parsing. Cleanup Lambda handles most cases.
4. If site_info is wrong but sf_account looks correct, the issue is in the site_info CREATE query.

### ⚠️ Silent failure risk

If Skyvia sync fails silently, the S3 files are stale but the Lambda still succeeds using old data.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: Salesforce*