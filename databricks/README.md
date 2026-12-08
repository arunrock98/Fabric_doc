# Databricks Questions — Data Engineering Practice Q&A

Practice questions with answers and short explanations, collected while preparing for Databricks Data Engineering assessments (Lakeflow Connect, Lakeflow Jobs, Lakeflow Spark Declarative Pipelines, DevOps).

Correct answers are marked **bold** with ✅.

| # | Topic | Questions |
|---|---|---|
| 01 | [Data Ingestion with Lakeflow Connect](01-data-ingestion.md) | 20 |
| 02 | [Deploy Workloads with Lakeflow Jobs](02-lakeflow-jobs.md) | 20 |
| 03 | [Build Data Pipelines with Lakeflow Spark Declarative Pipelines](03-spark-declarative-pipelines.md) | 20 |
| 04 | [DevOps Essentials for Data Engineering](04-devops-testing.md) | 22 |

**Total: 82 questions** · Last updated: 2026-12-08

## Quick reference

| Concept | Key point |
|---|---|
| Bronze / Silver / Gold | Raw ingestion / cleaned & conformed / business aggregates |
| CTAS | One-time, ad hoc; creates a Delta table by default |
| COPY INTO | Incremental batch; skips already-loaded files (legacy → use streaming tables) |
| Auto Loader | Millions of files, near real time, schema evolution, `_rescued_data` |
| Standard vs managed connectors | Cloud storage vs external DBs/SaaS (managed by Databricks) |
| Streaming table | Append-only, incremental via checkpoints |
| Materialized view | Precomputed query results, incremental refresh when possible |
| Expectations | `EXPECT` → warn / `DROP ROW` / `FAIL UPDATE`; metrics in event log |
| AUTO CDC INTO | Inserts/updates/deletes with `SEQUENCE BY`; SCD 1 & 2 |
| Full refresh | Clears STs + checkpoints and rebuilds everything |
| Job vs task | Task = unit of work; job = orchestration of tasks |
| Repair run | Failed task + downstream dependents only |
| For Each / If-else | Looping / branching control flow |
| Job cluster vs serverless | Job cluster: per-run, auto-terminates, slower start |
| Jobs as code | SDK or bundles → Git, PR review, identical deploys per environment |
| Bundle variables | Declare at top-level `variables`; targets only override |
| Source-linked deployment | Workspace deploys to dev reference source files; `.bundle/.../files` stays empty |
| Unit vs integration tests | Isolated synthetic data vs components together on realistic data |

> More questions will be added as I continue preparing.
