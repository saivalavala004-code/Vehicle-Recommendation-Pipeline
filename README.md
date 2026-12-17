# 🚗 Vehicle Recommendation MLOps Pipeline

> Modular SageMaker-oriented pipeline from data preparation to batch recommendations.

**ML and MLOps** · **Highlight:** Repeatable train-to-score workflow

`AWS SageMaker` · `XGBoost` · `Python`

## Overview

| | |
|---|---|
| **Problem** | Recommendation modelling needed a repeatable workflow to prepare data, train, evaluate and score. |
| **Solution** | A modular pipeline separating data preparation, XGBoost training, evaluation, batch scoring and recommendation output. |
| **Users** | Analytics and ML teams, and business consumers of recommendations |

## Impact

- Modular, repeatable ML stages
- Structured batch recommendation outputs

## Architecture

```mermaid
flowchart TB
  D[(📦 Training data)]:::data --> P
  subgraph SM[SageMaker-oriented pipeline]
    P[Data preparation]:::app --> X[🧠 XGBoost training]:::ai
    X --> E{{📏 Model evaluation}}:::guard
    E --> M[Accepted model]:::ai
    M --> S[Batch scoring]:::app
  end
  S --> R([🎯 Recommendation outputs]):::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

## End-to-end call flow

```mermaid
sequenceDiagram
  autonumber
  participant D as Data source
  participant P as Pipeline
  participant T as XGBoost training
  participant E as Evaluation
  participant B as Batch scoring
  participant C as Consumers
  D->>P: Approved training data
  P->>P: Validate and transform
  P->>T: Training features
  T->>E: Candidate model
  E->>B: Accepted model
  B->>B: Score batch dataset
  B-->>C: Recommendation records
```

## AI and engineering concepts

| Concept | How it applies |
|---|---|
| **Gradient boosting** | XGBoost learns non-linear patterns in tabular data. |
| **Modular MLOps** | Each stage can be tested and rerun on its own. |
| **Batch inference** | Recommendations are produced in scheduled or on-demand batches. |

### Step by step

1. Workflow obtains the approved training dataset.
2. Validate and transform records into model inputs.
3. SageMaker-oriented workflow coordinates pipeline stages.
4. Fit the recommendation model using prepared features.
5. Calculate configured evaluation metrics.
6. Apply the accepted model to the scoring dataset.
7. Transform scoring results into recommendation records.
8. Make the structured recommendation output available downstream.

## Tech stack

| Layer | Technology |
|---|---|
| ML | XGBoost |
| Platform | AWS SageMaker-oriented workflow |
| Language | Python |

## Techniques used

- Modular data preparation
- XGBoost training
- Model evaluation
- Batch scoring

## Evals (proposed)

Offline ranking/recommendation metrics appropriate to the task (for example precision@k/recall@k or NDCG if ranked recommendations are produced), data-quality checks, temporal validation, segment-level performance, and batch-output integrity. Select metrics based on the actual business objective.

| Metric | What it measures |
|---|---|
| Precision@k, recall@k, NDCG | Recommendation ranking quality |
| Temporal holdout | Performance on later data |
| Data checks | Input and output integrity |

## Observability (proposed)

Track pipeline run IDs, dataset/model versions, training duration, evaluation metrics, batch row counts, and failed stages.

| Stage | Signals to capture |
|---|---|
| Pipeline | Run ID, failed stage |
| Model | Data and model versions, metrics |
| Scoring | Row counts, score drift |

## Safety and guardrails (recommended)

Restrict access to data and outputs.

## Production hardening (next steps)

- Track data and model versions per run
- Add drift monitoring

---
*Sanitized case study. No proprietary code, data or internal identifiers are included.*

[← Back to portfolio](../../README.md)
