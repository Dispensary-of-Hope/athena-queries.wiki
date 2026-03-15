# Dispensary of Hope — Data & Analytics System

## Quick links

| Resource | Location |
|---|---|
| 📊 Athena Health Report (live inventory) | [Google Sheet — Health Report](GOOGLE_SHEET_LINK_HERE) |
| 🗺️ System Overview | [Lucidchart — Full Architecture](LUCIDCHART_LINK_HERE) |
| 📋 Pipeline Page Template | [Template](https://github.com/Dispensary-of-Hope/athena-queries/wiki/Pipeline-Template) |

---

## How data flows

```mermaid
flowchart LR
    subgraph Sources["📦 Source Systems"]
        SF["Salesforce<br/><i>Sites, accounts, donors</i>"]
        FN["Finale Inventory<br/><i>Stock, orders, lots</i>"]
        EL["Elsevier GSDD<br/><i>Drug data, pricing</i>"]
        IQ["IQVIA<br/><i>Market data, target list</i>"]
        PH["Population Health<br/><i>Census, CDC, CMS</i>"]
        INT["Internal<br/><i>Finance, marketing</i>"]
    end

    subgraph AWS["☁️ AWS Processing"]
        S3["S3 Buckets"]
        LM["17 Lambda Functions<br/><i>Nightly 20:05–00:00 CT</i>"]
        ATH["Amazon Athena<br/><i>372 objects</i>"]
        QS["QuickSight SPICE<br/><i>215 datasets</i>"]
    end

    subgraph Dashboards["📊 23 Production Dashboards"]
        NE["NE / Exec<br/><i>3 dashboards</i>"]
        AM["Acct Mgmt<br/><i>3 dashboards</i>"]
        SC["Supply Chain<br/><i>3 dashboards</i>"]
        PS["Pharm Services<br/><i>4 dashboards</i>"]
        OP["Operations<br/><i>3 dashboards</i>"]
        EX["Exec / Finance<br/><i>3 dashboards</i>"]
    end

    SF & FN & EL & IQ & PH & INT --> S3
    S3 --> LM --> ATH --> QS
    QS --> NE & AM & SC & PS & OP & EX

    style S3 fill:#F57F17,color:#fff,stroke:#E65100
    style LM fill:#1E88E5,color:#fff,stroke:#1565C0
    style ATH fill:#7B1FA2,color:#fff,stroke:#4A148C
    style QS fill:#7B1FA2,color:#fff,stroke:#4A148C
```

**Key concept:** Athena tables are **destroyed and rebuilt** every night, not updated. If a Lambda fails, the table may not exist until the next successful run.

---

## Nightly pipeline sequence

Lambdas run in this order. Later pipelines depend on earlier ones completing first.

```mermaid
flowchart TD
    subgraph Evening["🌙 Evening (20:05–22:05)"]
        QN["20:05 — Quarterly Numbers<br/><i>5 objects → 9 views</i>"]
        IR["20:05 — Insulin Reconciliation<br/><i>3 objects → 1 dashboard</i>"]
        DV["22:05 — NE & AM Dashboard Views<br/><i>8 objects → 4 dashboards</i>"]
    end

    subgraph Night["🌃 Night (22:30–22:53)"]
        SFC["22:30 — Salesforce<br/><i>7 objects → 49 views</i>"]
        FO["22:35 — Finale Orders<br/><i>3 objects → 17 views</i>"]
        SO["22:40 — Sales Orders<br/><i>2 objects → 21 views</i>"]
        IM["22:47 — Inventory Master<br/><i>2 objects → 55 views</i>"]
        DT["22:51 — Donor Tables<br/><i>11 objects → 31 views</i>"]
        OT["22:52 — Distribution + Ordering Tool<br/><i>4 objects</i>"]
        SC["22:53 — Supply Chain Summary<br/><i>6 objects</i>"]
        PM["22:53 — PAM's Dashboard<br/><i>1 object</i>"]
    end

    subgraph Morning["🌅 Next Day"]
        TH["07:00 — Targeted Historical Orders"]
        RI["12:00 — Running Inventory<br/><i>3 objects → 19 views</i>"]
        SP["~00:00 — QuickSight SPICE Refresh<br/><i>215 datasets</i>"]
    end

    QN & IR --> DV
    DV --> SFC --> FO --> SO --> IM --> DT --> OT --> SC & PM
    PM --> SP
    SC --> TH
    TH --> RI

    style IM fill:#C62828,color:#fff,stroke:#B71C1C
    style SFC fill:#E65100,color:#fff,stroke:#BF360C
    style DT fill:#E65100,color:#fff,stroke:#BF360C
    style SP fill:#7B1FA2,color:#fff,stroke:#4A148C
```

> 🔴 **Red = highest blast radius.** Inventory Master (55 downstream views) and Salesforce (49 views) are the two most critical pipelines. If either fails, most dashboards go stale.

---

## Pipeline index

### Nightly Athena refresh chain

| Time | Pipeline | Objects | Impact |
|---|---|---|---|
| 20:05 | [Quarterly Numbers](Quarterly-Numbers) | 5 | 9 views, 7 dashboards |
| 20:05 | [Quarterly Insulin Reconciliation](Pipeline-Quarterly-Insulin-Reconciliation) | 3 | 1 dashboard |
| 22:05 | [NE & AM Reports](NE-and-AM-Reports) | 8 | 4 dashboards |
| 22:30 | [Salesforce](Salesforce) | 7 | 49 views, 17 dashboards |
| 22:35 | [All Orders 2017+](All-Orders-2017-to-Present) | 3 | 17 views |
| 22:40 | [Sales Orders 2015+](Sales-Orders-2015-to-Present) | 2 | 21 views |
| 22:47 | [Inventory Master](Pipeline-Inventory-Master) | 2 | 55 views, 20 dashboards |
| 22:51 | [Supply Chain / Donor Tables](Supply-Chain) | 11 | 31 views |
| 22:52 | [Distribution](Distribution) | 2 | 5 views |
| 22:53 | [Supply Chain Summary](Pipeline-Supply-Chain-Summary) | 6 | 6 views |
| 22:53 | [PAM's Dashboard](Pipeline-Pams-Dashboard) | 1 | 2 dashboards |
| 07:00 | [Targeted Historical Orders](Pipeline-Targeted-Orders) | 1 | 1 dashboard |
| 12:00 | [Running Inventory](Pipeline-Running-Inventory) | 3 | 19 views |

### Scheduled pipelines (non-Athena)

| Schedule | Pipeline | What it does |
|---|---|---|
| Mon–Fri 1 AM | [Allocation DynamoDB](Pipeline-Allocation-DynamoDB) | Updates eHope ordering limits from inventory |
| Mon–Fri 6 AM | [DSCSA Tracelink](Pipeline-DSCSA) | Imports EPCIS serialization files |
| Daily | [Marketing](Pipeline-Marketing) | GA4, LinkedIn, Formstack data |
| Periodic | [Elsevier GSDD](Elsevier-GSD) | Drug reference data (40+ tables) |
| Periodic | [Site Stratification](Pipeline-Site-Stratification) | Weighted utilization scores |

### Manual / periodic

| Pipeline | Frequency | Who |
|---|---|---|
| [IQVIA Target List](IQVIA-Target-List-Primary) | Quarterly | Clinical Informatics |
| [Charitable Formulary](Pipeline-Charitable-Formulary) | As needed | Pharmacy Services |
| [Optum / Population Health](Pipeline-Optum-Tool) | Annual | Clinical Informatics |
| [Financial Data](Pipeline-Financial-Data) | Monthly | Finance |

### View-only (no Step Function)

[Customer Reports](Customer-Reports) · [Pharmacy Reports](Pipeline-Pharmacy-Reports) · [Hope Goals](Pipeline-Hope-Goals) · [IT & Analytics](IT-and-Analytics) · [BundleB2B](BundleB2B-Orders-and-Products) *(legacy)*

---

## Dashboard lookup

**Dashboard looks wrong? Find it here → check the pipelines in order.**

| Dashboard | Check these pipelines (in order) |
|---|---|
| Prod - AM Dashboard | Salesforce → Inventory Master → Donor Tables |
| Prod - Charitable Formulary | Inventory Master → Donor Tables → All Orders 2017+ |
| Prod - Customer Reports | Salesforce → Sales Orders → Inventory Master → Donor Tables |
| Prod - Destruction of Drugs | Inventory Master → All Orders 2017+ → Donor Tables |
| Prod - Distribution by Drug Class | Inventory Master |
| Prod - DoH Dashboard | Salesforce → All Orders 2017+ → Inventory Master → Donor Tables |
| Prod - Donor Report | Salesforce → Inventory Master → Donor Tables → Quarterly Numbers |
| Prod - eHope Reports | Salesforce → Inventory Master → Donor Tables → Quarterly Numbers |
| Prod - Insulin Tracker | Salesforce → Inventory Master → Donor Tables |
| Prod - IQVIA Target List | Salesforce |
| Prod - Irregular Orders | Salesforce → Sales Orders → Inventory Master → Donor Tables |
| Prod - IT & Analytics | Inventory Master |
| Prod - NE Exec Dashboard | Salesforce → All Orders 2017+ → Sales Orders → Inventory Master |
| Prod - NE_Customer_Reports | Salesforce → All Orders 2017+ → Sales Orders → Inventory Master |
| Prod - Ordering Tool | Inventory Master → Donor Tables |
| Prod - Pam's Dashboard | Salesforce → Inventory Master → Donor Tables → PAM's Dashboard |
| Prod - Pharmacy Services | Salesforce → All Orders 2017+ → Inventory Master → Donor Tables |
| Prod - Planned Usage Tracking | Salesforce → Donor Tables |
| Prod - Product Data | Salesforce → All Orders 2017+ → Inventory Master → Running Inventory |
| Prod - Quarterly Number Review | Salesforce → All Orders 2017+ → Sales Orders → Inventory Master |
| Prod - Supply Chain | Salesforce → All Orders 2017+ → Inventory Master → Running Inventory |

---

## Naming conventions

| Pattern | Meaning | Example |
|---|---|---|
| `view_` prefix | Derived Athena view (SQL, no stored data) | `view_inventory_master` |
| `sf_` prefix | Salesforce object export | `sf_account` |
| `refresh_drop_*` | Lambda that drops tables before rebuild | `refresh_drop_salesforce_tables_production` |
| `refresh_create_*` | Lambda that creates/recreates tables | `refresh_create_inventory_master_production` |
| `__c` suffix on columns | Custom Salesforce field | `ehope_type__c` |
| S3: `lambdarefreshresults/` | Lambda-generated output | `orders_with_companyid` |
| S3: `elsevier-exports/` | Elsevier GSDD via SFTP/crawler | `product`, `package` |
| S3: `iqviatables/` | IQVIA data (quarterly + automated) | `iqvia_target_primary` |
| S3: `historical-data-powerbi/` | Legacy CSV imports (pre-2021) | `historical_doses_wac_shipped` |

---

## General troubleshooting

| Step | Check | How |
|---|---|---|
| 1 | SPICE refresh | QuickSight → Datasets → last ingestion status |
| 2 | Lambda execution | CloudWatch → Lambda → errors/timeouts |
| 3 | Source data freshness | S3 console → file timestamps |
| 4 | Upstream pipelines | Dashboard lookup above → check each in order |

> ⚠️ **Most dangerous failure:** A Lambda succeeds but reads stale source data. Everything reports "success" but numbers are from yesterday. The [weekly health report](GOOGLE_SHEET_LINK_HERE) catches this by comparing rebuild timestamps.

---

## System health (March 2026)

| Metric | Count |
|---|---|
| Total Athena objects | 372 (162 tables + 210 views) |
| 🟢 Healthy | 139 |
| 🟡 Infrastructure | 72 |
| 🔴 Stale (SPICE failing) | 3 |
| ⚫ Orphan (unused) | 158 |
| QuickSight production analyses | 23 |
| QuickSight datasets (SPICE) | 196 |

---

*Last updated: March 2026 | Maintained by: IT/Analytics/Clinical Informatics*
