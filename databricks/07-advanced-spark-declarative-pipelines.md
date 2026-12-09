# 07 · Advanced Techniques with Apache Spark Declarative Pipelines

AUTO CDC and SCD Type 2, expectations (DROP ROW / FAIL UPDATE), the quarantine pattern, multi-flow ingestion, multiplex fan-out, VARIANT, schema hints, rescued data, table properties, tags, Iceberg reads.

[← Back to index](README.md)

---

### Q1. In an AUTO CDC INTO flow, what is the purpose of the SEQUENCE BY clause?
- It defines which columns to include in the output
- **It ensures CDC events are applied in chronological order based on the specified column** ✅
- It specifies the primary key for the target table
- It generates an auto-incrementing ID for the table

**Why:** Handles out-of-order and multiple changes per key. Keys come from `KEYS`.

### Q2. Silver ST with `EXPECT (stock_level >= 0) ON VIOLATION DROP ROW`; 500 processed, 12 violations, 488 in the table. What happened to the 12?
- They were flagged with is_quarantined = TRUE
- They were written to a separate quarantine table automatically
- They triggered a FAIL UPDATE
- **They were permanently deleted and cannot be recovered** ✅

**Why:** DROP ROW drops failing records before writing; only counts are kept in metrics/event log. (Originals may still exist upstream in Bronze/source.)

### Q3. Why can't Iceberg reads be enabled directly on pipeline-managed streaming tables or materialized views?
- Materialized views do not use the Delta Lake format
- Iceberg does not support streaming ingestion
- **Pipeline-managed tables cannot have the required `delta.universalFormat.enabledFormats` property set directly** ✅
- Streaming tables do not support columnar storage

**Why:** Iceberg reads need UniForm properties; workaround is a sink / downstream regular Delta table with UniForm.

### Q4. 10,000 JSON records into Bronze; 50 are malformed; `_rescued_data` is included. State after the run?
- **10,000 records are written; the 50 malformed records have their raw strings captured in `_rescued_data`** ✅
- 9,950 written; 50 dropped
- 10,000 written; 50 contain only NULLs
- The pipeline fails

### Q5. `schemaHints => 'delivery_status STRING, insurance_cost STRING'`; batch_1 lacks those columns, batch_2 has them. Result?
- schemaHints rejects batch_1
- **batch_1.csv rows will have NULL for the new columns; batch_2.csv rows will have actual values** ✅
- Both columns captured in `_rescued_data` for batch_1
- The pipeline fails on batch_1

### Q6. `SELECT * FROM users_silver WHERE __END_AT IS NULL` on an SCD Type 2 table returns what?
- All permanently deleted users
- Users missing an expiration date due to corruption
- **The currently active version of all users** ✅
- The complete history of all user changes

### Q7. What does `'pipelines.reset.allowed' = 'false'` prevent on a Bronze streaming table?
- New flows writing to the table
- Automatic schema evolution
- **Full table refreshes that would truncate data and remove checkpoints** ✅
- Downstream queries

**Why:** Protects Bronze history that can't be re-ingested (expired files, Kafka retention). Incremental updates continue.

### Q8. SCD2 table shows the same user_id with the old email closed at 2026-01-02 14:30 and a new email row starting then with `__END_AT = NULL`. Which CDC operation caused it?
- **UPDATE** ✅
- DELETE
- INSERT
- MERGE

### Q9. Quarantine pattern: WARN-only tracking table with `NOT(item_count >= 0 AND transaction_value >= 0) AS is_quarantined`; 208 valid, 9 quarantined. Primary benefit over DROP ROW?
- Improves query performance by partitioning
- **It preserves all invalid records with detailed failure tracking for audit and remediation** ✅
- Automatically fixes data quality issues
- Reduces storage costs

### Q10. What do `__START_AT` and `__END_AT` represent in an SCD Type 2 table?
- Pipeline execution start and end times
- Checkpoint timestamps
- File arrival and ingestion times
- **The valid time range during which a specific version of a record was active** ✅

**Why:** Values come from the SEQUENCE BY column; `__END_AT` is NULL for the current version.

### Q11. Consolidate Alpha (CSV), Beta (CSV) and Gamma (JSON) daily files into one Bronze streaming table. Best approach?
- **Create three explicit CREATE FLOW definitions that each INSERT INTO the same Bronze target table BY NAME** ✅
- UNION ALL three streaming tables
- A single flow with wildcard paths
- A materialized view merging three Bronze tables

```sql
CREATE OR REFRESH STREAMING TABLE transactions_bronze;

CREATE FLOW alpha_flow AS INSERT INTO transactions_bronze BY NAME
SELECT * FROM STREAM read_files('/Volumes/.../alpha', format => 'csv');
-- repeat for beta (csv) and gamma (json)
```

**Why:** Independent checkpoints per flow; sources can be added/removed without a full refresh; BY NAME aligns differing column orders.

### Q12. Purpose of including `_metadata.file_name` when ingesting into Bronze?
- Stores file size for cost tracking
- Automatically partitions by file
- **Provides the source file name for data lineage and debugging** ✅
- Determines file processing order

### Q13. `TRY_CAST(transaction_value AS DOUBLE)` on the value "N/A" gives what?
- **A NULL value** ✅
- A runtime exception
- The string "N/A"
- 0.0

**Why:** TRY_CAST returns NULL on failure (CAST errors under ANSI). Catch it with an expectation.

### Q14. Multiplex Bronze uses `PARSE_JSON` into a VARIANT column and errors that VARIANT is not supported. Most likely cause?
- VARIANT can't be used in streaming tables
- PARSE_JSON only works with JSON files, not Parquet
- **The table is missing TBLPROPERTIES `'delta.feature.variantType-preview' = 'supported'`** ✅
- VARIANT is only supported in Gold materialized views

### Q15. `EXPECT (user_id IS NOT NULL) ON VIOLATION FAIL UPDATE`; 1,000,000 valid + 1 invalid record. Result?
- 999,999 written, 1 quarantined
- **The entire pipeline update fails, and zero records are committed to the table** ✅
- All written with a warning
- 999,999 written, 1 dropped

### Q16. Primary purpose of explicit CREATE FLOW definitions vs default single-flow AS SELECT?
- Automatically enable Liquid Clustering
- Execute faster
- No checkpoint management required
- **Allow multiple source queries to write to a single target table independently** ✅

### Q17. In a multiplex streaming pipeline, purpose of the "fan-out" step after Bronze?
- Duplicate records across regions
- Compress the data
- Merge all event types into one denormalized table
- **Filter and route different event types into separate, domain-specific Silver tables** ✅

### Q18. Expectations defined inside three individual CREATE FLOW statements instead of on the target Bronze table. Consequence?
- Improves execution speed
- Enables liquid clustering on flows
- **Invalid syntax; constraints must be defined centrally on the target table** ✅
- Creates three quarantine tables automatically

### Q19. Primary role of Unity Catalog tags (e.g. `SET TAGS ('domain' = 'finance')`) in a multi-layer pipeline?
- Automatically enforce row-level security
- Act as secondary indexes
- Trigger pipeline reruns
- **Provide semantic metadata for organization, discoverability, and governance of pipeline objects** ✅

### Q20. In the quarantine pattern, why use inverse logic (`NOT(all rules pass)`) instead of DROP ROW on the tracking table?
- Improves ingestion performance
- Automatically corrects formatting errors
- **Ensures all records are written and flagged, so downstream views can route valid and invalid records safely** ✅
- Required to process VARIANT columns
