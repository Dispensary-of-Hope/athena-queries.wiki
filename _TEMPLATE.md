# Pipeline: [Pipeline Name]

> **Schedule:** [e.g., Nightly at ~22:47 CT]  
> **EventBridge Rule:** `[rule-name]`  
> **Step Function:** [`step_function_name`](https://console.aws.amazon.com/states/home?region=us-east-1#/statemachines/view/arn:aws:states:us-east-1:276910288805:stateMachine:STEP_FUNCTION_NAME)  
> **Blast Radius:** [X] downstream views → [Y] production dashboards  

## What it does

[1-3 sentences in plain English. What business problem does this solve? Who uses the output?]

## Pipeline flow

<!-- Copy this mermaid block and edit the node names/descriptions to match your pipeline.
     GitHub wiki renders this automatically — no images needed. -->

```mermaid
flowchart LR
    subgraph Sources["📦 Sources"]
        S1["source_table_1<br/><i>What it provides</i>"]
        S2["source_table_2<br/><i>What it provides</i>"]
    end

    subgraph Steps["⚡ Step Function"]
        L1["1️⃣ DROP<br/>lambda_drop_name"]
        L2["2️⃣ CREATE<br/>lambda_create_name"]
    end

    subgraph Output["✅ Output"]
        O1[["🟢 output_table_or_view<br/>X columns | Y downstream views"]]
    end

    S1 & S2 --> L2
    L1 --> L2 --> O1

    style O1 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style L1 fill:#E53935,color:#fff,stroke:#B71C1C
    style L2 fill:#1E88E5,color:#fff,stroke:#1565C0
```

<!-- Tips for the diagram:
     - flowchart LR = left to right, flowchart TD = top to bottom
     - Use LR for simple pipelines (3-4 steps), TD for complex ones
     - Red (#E53935) = DROP steps, Blue (#1E88E5) = CREATE steps, Green (#2E7D32) = outputs
     - Add subgraph "📊 Dashboards" if you want to show downstream dashboard names
     - For circular pipelines, add a return arrow and a callout note
-->

## Reads from

| Source Table | What it provides | Refreshed by |
|---|---|---|
| `table_name` | [what fields/data it contributes] | [which pipeline or manual process] |
| `table_name` | [description] | [pipeline name (time)] |

## Execution sequence

| # | Lambda | What it does |
|---|---|---|
| 1 | [`lambda_name`](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/LAMBDA_NAME) | [plain English description] |
| 2 | [`lambda_name`](link) | [description] |

## What it creates

| Object | Type | Columns | Purpose |
|---|---|---|---|
| `object_name` | Table | [#] | [what it contains and why] |
| `view_name` | View | [#] | [what it contains and why] |

## Downstream impact

**Dashboards:** [list production dashboards]

**Key downstream views:**
- `view_name` — [brief purpose]
- `view_name` — [brief purpose]

## ⚠️ Things you should know

<!-- Business logic, hardcoded values, join gotchas, common confusion -->

- [Important gotcha]
- [Non-obvious behavior]
- [Field meanings that cause confusion]

## If something goes wrong

### [Symptom: what the user sees]

1. Check CloudWatch → Lambda → `lambda_name` for errors
2. Check source data freshness: `s3://bucket/prefix/`
3. Check QuickSight SPICE refresh status
4. [Pipeline-specific steps]

### ⚠️ Silent failure risk

[Describe the scenario where everything reports success but data is stale]

---

*Last verified: [date] | Owner: [name/team] | Health report domain: [domain]*
