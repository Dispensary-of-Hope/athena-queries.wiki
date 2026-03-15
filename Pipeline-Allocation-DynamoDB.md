# Pipeline: Allocation DynamoDB

> **Schedule:** Mon–Fri at 1:00 AM CT  
> **EventBridge Rule:** `tl-allocation-refresh`  
> **Step Function:** [`Dynamo_target_list_allocation_refresh`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:Dynamo_target_list_allocation_refresh)  
> **Blast Radius:** 3 downstream views → 2 production dashboards  

## What it does

Controls how many units of each product a site can order through eHope (BigCommerce). Maintains a DynamoDB table of NDC-level allocation limits and automatically adds new products as they appear in inventory.

## Pipeline flow

```mermaid
flowchart TD
    DDB[("🔵 DynamoDB<br/>target_list_ndc_priority<br/><i>NDC allocations</i>")]

    subgraph Step1["Step 1: Export to S3"]
        L1["dynamo_tl_allocation_to_s3"]
    end

    S3[("📂 S3<br/>s3://iqviatables/<br/>dynamo_tl_allocation_updates/")]

    ATH["📋 Athena Table<br/>dynamo_tl_allocation_updates"]

    subgraph Step2["Step 2: Find new NDCs"]
        L2["update_dynamo_tl_ndc_priority"]
    end

    VIM["🟢 view_inventory_master<br/><i>Available NDCs with qty > 0</i>"]
    IQ["📋 iqvia_target_primary<br/><i>Target list product names</i>"]

    subgraph Rules["Allocation Rules"]
        R1["Lilly NDCs (11 hardcoded) → 100"]
        R2["P1 (non-Lilly) → 50"]
        R3["P2 / P3 → 100"]
        R4["P4 → 50"]
    end

    subgraph Downstream["📊 Downstream"]
        V1["view_available_inventory"]
        V2["view_committed_order_allocation"]
        V3["view_inventory_with_allocation"]
        D1["Prod - DoH Dashboard"]
        D2["Prod - Customer Reports"]
    end

    DDB --> L1 --> S3 --> ATH
    ATH --> L2
    VIM --> L2
    IQ --> L2
    L2 --> Rules --> DDB

    ATH --> V1
    ATH --> V2
    ATH --> V3
    V1 --> D2
    V2 --> D1
    V3 --> D1

    style DDB fill:#1565C0,color:#fff,stroke:#0D47A1
    style S3 fill:#F57F17,color:#fff,stroke:#E65100
    style L1 fill:#1E88E5,color:#fff,stroke:#1565C0
    style L2 fill:#1E88E5,color:#fff,stroke:#1565C0
    style VIM fill:#2E7D32,color:#fff,stroke:#1B5E20
    style R1 fill:#C62828,color:#fff,stroke:#B71C1C

    linkStyle 7 stroke:#C62828,stroke-width:2px
```

> 🔁 **Circular pipeline:** DynamoDB → S3 → Athena → DynamoDB. The Athena table `dynamo_tl_allocation_updates` is both an output of step 1 and an input to step 2.

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`dynamo_tl_allocation_to_s3`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/dynamo_tl_allocation_to_s3) | Scans DynamoDB and exports all rows as CSV to S3 |
| 2 | [`update_dynamo_tl_ndc_priority`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/update_dynamo_tl_ndc_priority) | Finds new NDCs in inventory, assigns allocation limits, writes to DynamoDB |

Steps 3+ are on the DynamoDB/BigCommerce side (separate documentation).

## Allocation business rules

Step 2 assigns `max_ship_qty` based on priority and a hardcoded Lilly NDC list:

| Condition | max_ship_qty | Notes |
|---|---|---|
| NDC is in the Lilly list (11 specific NDCs) | **100** | Insulin products with special allocation |
| Priority = P1 (not on Lilly list) | **50** | High-priority, standard allocation |
| Priority = P2 or P3 | **100** | Mid-priority, higher allocation |
| Priority = P4 | **50** | Low-priority, standard allocation |

### 🔴 Hardcoded Lilly NDC list (requires manual code update)

```
00002871501  00002143380  00002318280  00002143480
00002821501  00002223680  00002751001  00002879759
00002771559  00002831501  00002879959
```

If Lilly adds or discontinues products, the Lambda `update_dynamo_tl_ndc_priority` must be updated manually.

## ⚠️ Things you should know

- Step 2 only adds **new** NDCs. It does not update existing records. To change an existing NDC's `max_ship_qty`, update DynamoDB directly.
- The query filters on `available_qty > 0` — products with zero inventory are excluded until stock arrives.
- If `view_inventory_master` is stale when step 2 runs (timing issue), new products won't be detected until the next run.

## If something goes wrong

### New product is in stock but sites can't order it

1. Check `view_inventory_master` — does the NDC exist with `available_qty > 0`?
2. Query `dynamo_tl_allocation_updates` in Athena — is the NDC there?
3. If not, check CloudWatch → `update_dynamo_tl_ndc_priority` for errors
4. If it's in Athena but not in eHope, the issue is the DynamoDB → BigCommerce sync (separate pipeline)

### Product shows wrong max order quantity

1. Check priority in `iqvia_target_primary`
2. Check if NDC is in the hardcoded Lilly list (gets 100 regardless of priority)
3. Step 2 only adds new NDCs — existing records must be updated in DynamoDB directly

---

*Last verified: March 2026 | Owner: IT/Analytics/Informatics | Health report domain: IQVIA / Target List*
