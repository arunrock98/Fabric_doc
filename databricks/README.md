# Databricks Questions — Data Engineering Practice Q&A

Practice questions with answers and short explanations, collected while preparing for Databricks Data Engineering assessments (Lakeflow Connect, Lakeflow Jobs, Lakeflow Spark Declarative Pipelines, DevOps, Declarative Automation Bundles, Data Privacy & Compliance, Advanced SDP, Performance & Cost).

Correct answers are marked **bold** with ✅.

| # | Topic | Questions |
|---|---|---|
| 01 | [Data Ingestion with Lakeflow Connect](01-data-ingestion.md) | 20 |
| 02 | [Deploy Workloads with Lakeflow Jobs](02-lakeflow-jobs.md) | 20 |
| 03 | [Build Data Pipelines with Lakeflow Spark Declarative Pipelines](03-spark-declarative-pipelines.md) | 20 |
| 04 | [DevOps Essentials for Data Engineering](04-devops-testing.md) | 22 |
| 05 | [CI/CD with Declarative Automation Bundles](05-declarative-automation-bundles.md) | 18 |
| 06 | [Data Privacy & Compliance](06-data-privacy-compliance.md) | 20 |
| 07 | [Advanced Techniques with Spark Declarative Pipelines](07-advanced-spark-declarative-pipelines.md) | 20 |
| 08 | [Performance & Cost Optimization](08-performance-cost-optimization.md) | 20 |

**Total: 160 questions** · Last updated: 2026-12-09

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
| Bundle CLI | `init` (template) · `validate` (check only) · `deploy -t <target>` · `run` · `destroy` (deletes deployed resources) |
| Development mode | `[dev <user>]` prefix + dev tag, paused schedules, concurrent runs |
| Production mode | Git branch check, no `--compute-id` override, service principal recommended |
| Variable types | `type: complex` for maps/lists; `lookup:` resolves names to IDs |
| Variable precedence | `--var` → `BUNDLE_VAR_*` → override file → target → default |
| Continuous deployment | Auto-release to prod with no manual gate (delivery keeps a gate) |
| Testing pyramid | Unit (functions) → Integration (components) → System (end-to-end) |
| Pseudonymized ≠ anonymized | Salted hash + quasi-identifiers (birth date, postcode) = still personal data |
| Hash vs encrypt vs tokenize | Salted sha2 = deterministic join key; AES-GCM = random IV, not joinable; token vault = governed re-identification |
| Erasure with deletion vectors | DELETE hides rows → `REORG ... APPLY (PURGE)` → `VACUUM` after 7-day retention |
| Data Classification | Background scans, HIGH/LOW confidence, exclude false positives in review panel, custom classifiers |
| ABAC | Governed tags only; policy `TO/EXCEPT` decides who; mask UDF just transforms; schema policies cover new tables |
| Dynamic view vs column mask | Base-table grant bypasses a view; masks/ABAC apply on every path |
| HIPAA | Regulation, not certification — BAA + compliance security profile + your own controls |
| SCD Type 2 (AUTO CDC) | `SEQUENCE BY` orders events; `__START_AT`/`__END_AT` validity; current rows = `__END_AT IS NULL` |
| DROP ROW vs FAIL UPDATE vs WARN | Drop failing rows / roll back whole update / keep and log |
| Quarantine pattern | WARN-only tracking table + `NOT(all rules) AS is_quarantined` → valid & quarantined views |
| Multi-flow ingestion | Several `CREATE FLOW ... INSERT INTO target BY NAME`; expectations go on the target table |
| Multiplex fan-out | One Bronze (VARIANT payload) → filtered domain Silver tables |
| `pipelines.reset.allowed = false` | Protects a table from full refresh |
| Iceberg reads | Not settable on pipeline-managed tables → use a sink / regular Delta table with UniForm |
| Photon coverage | Python UDFs fall back; prefer built-ins, then Arrow/pandas UDFs |
| Query Profile | Start with the operator holding most aggregated task time; compare task time, not one wall-clock |
| Joins & skew | Broadcast small sides; AQE + filter nulls before hints/salting/bigger compute |
| Data skipping | Don't wrap filter columns in functions; use ranges on raw columns |
| Liquid clustering | Not with partitioning; `CLUSTER BY AUTO` needs managed table + Predictive Optimization (async) |
| Serverless | Spark Connect only (no RDD/sparkContext); `cache()` no-op; standard mode for jobs/pipelines only |
| Result cache | `from_result_cache = true` in query history; no Query Profile |
| Cost | `usage_quantity` (DBU) × `list_prices.pricing.default` joined on sku_name + cloud; usage policies tag only future serverless usage |
| Arrays | Higher-order functions (`aggregate`, `transform`) instead of explode + collect_list |
| Unit vs integration tests | Isolated synthetic data vs components together on realistic data |

> More questions will be added as I continue preparing.
