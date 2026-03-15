# Pipeline: IQVIA Target List Primary

> **Schedule:** Manual — updated quarterly  
> **EventBridge Rule:** `None (manual process)`  
> **Step Function:** [`None`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:None)  
> **Blast Radius:** 25 downstream views → 9 production dashboards  

## What it does

[IQVIA SMART](https://github.com/Dispensary-of-Hope/doh-documentation/blob/745040f1fa19f4831172c2e3183b025a70ad6b6a/IQVIA%20Documentation/SMART%20US%20Edition%20UserGuide_2019.pdf) is a database of manufacturer sales for each NDC. This table maps target list products with priority tiers and primary formulary status.

**This is a fully manual process.** Data is exported from IQVIA, manually edited to add primary status, and uploaded to S3. No Lambdas exist for this pipeline.

## Pipeline flow

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S0["IQVIA SMART export<br/><i>Target list products with priority</i>"]
        S1["Manual primary status<br/><i>Primary formulary designation</i>"]
    end
    subgraph Steps["⚡ Step Function"]
        L0["1️⃣ Manual export from IQVIA SMART portal"]
        L1["2️⃣ Manual editing"]
        L2["3️⃣ Manual upload to S3"]
        L3["4️⃣ Manual DROP/CREATE in Athena"]
    end
    subgraph Output["✅ Output"]
        O0[["iqvia_target_primary<br/>13 cols | 25 downstream"]]
    end
    subgraph Dashboards["📊 Dashboards"]
        D0["Charitable Formulary"]
        D1["DoH Dashboard"]
        D2["IT & Analytics"]
        D3["Insulin Tracker"]
        D4["Ordering Tool"]
        D5["Pam's Dashboard"]
        D99["+ 2 more"]
    end
    S0 & S1 --> L0
    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> O0
    O0 --> D0
    O0 --> D1
    O0 --> D2
    O0 --> D3
    O0 --> D4
    O0 --> D5
    O0 --> D99
    style L0 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L2 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L3 fill:#E53935,color:#fff,stroke:#B71C1C
    style O0 fill:#2E7D32,color:#fff,stroke:#1B5E20
```

## Reads from

| Source | What it provides | Refreshed by |
|---|---|---|
| `IQVIA SMART export` | Target list products with priority | IQVIA portal (quarterly) |
| `Manual primary status` | Primary formulary designation | Added manually to export |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`Manual export from IQVIA SMART portal`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/Manual export from IQVIA SMART portal) | Export target list with priority mappings |
| 2 | [`Manual editing`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/Manual editing) | Add primary formulary status column |
| 3 | [`Manual upload to S3`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/Manual upload to S3) | Upload to s3://iqviatables/target_primary_lists/ |
| 4 | [`Manual DROP/CREATE in Athena`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/Manual DROP/CREATE in Athena) | Drop and recreate iqvia_target_primary table |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `iqvia_target_primary` | Table | 13 | NDC-level target list: product name, priority (P1-P4), primary status, combined molecule, strength, Rx status, drug class (25 downstream views) |

## Downstream impact

**Dashboards (9):** Charitable Formulary, DoH Dashboard, IT & Analytics, Insulin Tracker, Ordering Tool, Pam's Dashboard, Pharmacy Services Dashboard, Product Data, Supply Chain Dashboard

## ⚠️ Things you should know

- **No Lambdas exist.** Entirely manual quarterly process.
- `target_list_product` = unique item on the target list regardless of brand/generic or dosage form. Mapped in IQVIA portal.
- `priority` = sourcing importance (P1 > P2 > P3 > P4). Mapped in IQVIA.
- `primary` = charitable formulary consistency. Manually added to the export.
- The IQVIA Additional Products file fills in product info for NDCs not in Elsevier.
- Between quarterly updates, new NDCs won't have priority or primary status assigned.

## If something goes wrong

### Priority or primary status is missing for products

1. Check when the last IQVIA upload happened: `s3://iqviatables/target_primary_lists/`
2. If a specific NDC is missing, it may not be in the current IQVIA export — check the SMART portal
3. Primary status is manually added — verify the export was edited before upload

### ⚠️ Silent failure risk

Between quarterly updates, all downstream views (view_inventory_master, allocation pipeline, etc.) use stale priority data. This is by design but worth noting.

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: IQVIA / Target List*