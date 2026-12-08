# 03 · Build Data Pipelines with Lakeflow Spark Declarative Pipelines

Streaming tables, materialized views, incremental processing, expectations, AUTO CDC, event log, parameters, triggered vs continuous.

[← Back to index](README.md)

---

### Q1. Delete all checkpoints, clear streaming tables, reprocess all source data and rebuild all downstream tables/MVs. Which action?
- Manually delete the pipeline and start it again
- Run the pipeline with different settings
- Select delete all and run the pipeline
- **Run the pipeline with a full table refresh** ✅

**Why:** Full refresh truncates streaming tables, resets checkpoints, reprocesses all source data and recomputes everything downstream.

### Q2. Pipeline configuration parameter `input_path`. Which SQL correctly references it?
```sql
CREATE OR REFRESH STREAMING TABLE raw_events
AS SELECT *
FROM STREAM read_files('${input_path}', format => 'json');
```
✅ **`'${input_path}'`**

**Why:** Parameters are substituted with `${name}` as text, so wrap in quotes for a string literal. In Python: `spark.conf.get("input_path")`.

### Q3. What mechanism lets SDP efficiently process only new data in subsequent runs?
- Periodic batch scheduling
- **Auto Loader combined with checkpoints to track ingestion progress** ✅
- Manual watermarking defined in SQL
- Full table rewrites on each run

### Q4. What processing/cost consideration motivates moving large batch notebook ETL to SDP?
- Batch notebook ETL cannot be scheduled
- Batch notebook ETL does not support distributed processing
- **Batch notebook ETL often fully reprocesses data on each run, increasing compute cost, whereas SDP manages incremental processing automatically** ✅
- Batch notebook ETL cannot use Auto Loader

### Q5. Running a pipeline the second time after new data landed — how many rows are processed?
- **Only the new rows added since the last run** ✅
- The original rows only
- All rows in the source volume
- Zero rows, requiring a manual refresh

### Q6. When a streaming table processes new data, how is it written to the target?
- Stored only in a temporary view
- Existing data is completely overwritten
- **New records are appended incrementally to the streaming table** ✅
- Records are merged with MERGE INTO semantics

**Why:** Streaming tables are append-only; upserts need AUTO CDC (APPLY CHANGES).

### Q7. Enrich streaming `orders_stream` with static `customers_dim`, letting the pipeline handle increments and ordering. Best approach?
- Convert `customers_dim` into a streaming table
- Manually cache the static table each run
- Run a separate batch job to join and overwrite
- **Join the streaming table with the static table in a declarative transformation and let the pipeline manage incremental updates** ✅

**Why:** Stream-static join — new orders are enriched with the current customer snapshot. Already-processed orders aren't recomputed when customers change (needs full refresh).

### Q8. Which feature improves reliability and reduces maintenance in SDP?
- Simplified Pipeline Authoring
- Version Control
- **Automated Scaling and Recovery** ✅
- Governance

### Q9. Gold aggregate of order counts per customer on `orders_silver`, stored and incrementally updated, refresh managed by the engine. Which SQL?
```sql
CREATE OR REFRESH MATERIALIZED VIEW customer_order_summary
AS
SELECT customer_id, COUNT(order_id) AS order_count
FROM orders_silver
GROUP BY customer_id;
```
✅ **Materialized view**

**Why:** Stores results and refreshes incrementally when possible. Streaming tables are append-only (bad for aggregates); plain views store nothing; INSERT INTO is manual.

### Q10. Which compute option is recommended for cost-effective, scalable SDP processing?
- Multi-node cluster
- Shared cluster
- Single-node cluster
- **Serverless compute** ✅

### Q11. What is the primary role of a materialized view in SDP?
- Raw data ingestion from external sources
- Tracking every historical change to records
- **Producing aggregated or derived results from upstream tables** ✅
- Enforcing schemas on incoming data

### Q12. What is the primary purpose of adding an expectation to a streaming table or MV?
- Convert JSON strings into structured columns
- Automatically partition data based on quality checks
- **Apply a data quality constraint that validates each record as it flows through, and optionally drop or flag invalid records** ✅
- Enforce a static schema

**Why:** `CONSTRAINT name EXPECT (cond)` → warn (default), `ON VIOLATION DROP ROW`, or `ON VIOLATION FAIL UPDATE`.

### Q13. What does the AUTO CDC INTO syntax accomplish?
- Schedules pipeline runs
- Deletes all data in the pipeline
- Automatically creates dashboards for CDC data
- **Simplifies change data capture by incrementally applying inserts, updates, and deletes to a target table** ✅

**Why:** Replaces APPLY CHANGES INTO; uses keys + `SEQUENCE BY` for out-of-order events; supports SCD Type 1 and 2.

### Q14. Bronze streaming table (JSON files) → Silver streaming table → aggregating MV. New files arrive and the pipeline runs. What happens?
- The entire pipeline is re-run from scratch
- New files ingested, STs incremental, but MV must be manually refreshed
- New files ingested, STs incremental, but MV always fully recomputed
- **Only the new files are ingested, downstream streaming tables are updated incrementally, and the materialized view is incrementally updated when possible** ✅

### Q15. What is the purpose of the event log and what does it provide?
- **It tracks pipeline runs, including start/end time, records processed, and errors or warnings from expectations or transformations** ✅
- It stores raw data before processing
- It logs only schema changes
- It records user access and permission changes

**Why:** Queryable via `event_log(TABLE(...))` — flow progress, expectation metrics, lineage, errors, autoscaling.

### Q16. JSON logs arrive continuously at `/Volumes/logs/events`. Which SQL defines streaming table `events_bronze`?
```sql
CREATE OR REFRESH STREAMING TABLE events_bronze
AS
SELECT *
FROM STREAM read_files('/Volumes/logs/events', format => 'json');
```
✅ **`CREATE OR REFRESH STREAMING TABLE ... FROM STREAM read_files(...)`**

**Why:** Without `STREAM`, `read_files` is a batch read; `CREATE OR REFRESH TABLE` isn't a streaming table.

### Q17. Daily incremental batch pipeline; source now delivers continuously; want near real time without rewriting transformations. What change?
- Convert to a notebook-based streaming job
- Add manual watermark logic
- **Change the pipeline trigger from scheduled to continuous execution** ✅
- Rewrite all tables as streaming-only SQL

### Q18. Which statement best describes the core purpose of Lakeflow SDP?
- **A declarative framework to define incremental batch or streaming pipelines in SQL or Python, handling orchestration, incremental processing, and failure recovery automatically** ✅
- A low-level library requiring manual orchestration
- Only handles ingestion
- Only for batch ETL

### Q19. Primary difference between a streaming table and a materialized view?
- STs only batch, MVs only streaming
- STs only raw data, MVs only final reporting
- **STs ingest and incrementally process incoming data from a source, while MVs incrementally maintain the results of a query over upstream tables when possible** ✅
- STs always recompute, MVs never recompute

### Q20. Migrating a full-reprocess batch ETL (ingest, clean, join, aggregate in one job) to SDP with Bronze > Silver > Gold. Best redesign?
- Convert batch SQL into Python and run unchanged
- Split into separate batch jobs and orchestrate manually
- Keep the single job and run it more often
- **Define a Bronze streaming table for raw ingestion, Silver tables for cleansing and enrichment, and Gold materialized views for aggregations, letting the pipeline manage dependencies and incremental updates** ✅
