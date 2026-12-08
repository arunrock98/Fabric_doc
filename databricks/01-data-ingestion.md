# 01 · Data Ingestion with Lakeflow Connect

Medallion layers, Lakeflow Connect, CTAS, COPY INTO, Auto Loader, `read_files`, rescued data, `_metadata`.

[← Back to index](README.md)

---

### Q1. In the Medallion Architecture, the Bronze layer is specifically intended for what?
- BI report generation
- Cleaned and filtered data
- **Raw data ingestion** ✅
- Business aggregation

**Why:** Bronze holds data as-is from source systems — the raw, auditable history you can reprocess. Silver = cleaned, Gold = business aggregates.

### Q2. Which layer typically stores cleaned and filtered data ready for downstream consumption?
- **Silver** ✅
- Gold
- Data Lake
- Bronze

**Why:** Silver holds cleaned, validated, deduplicated and conformed data. "Data Lake" is a storage concept, not a Medallion layer.

### Q3. What is the purpose of the Ingestion Gateway component in the Database ingestion flow?
- Running BI reports
- **Connecting to the source database** ✅
- Storing final Streaming Tables
- Managing user permissions

**Why:** The gateway connects to the source DB (e.g. SQL Server), extracts snapshots + CDC changes and stages them in a Unity Catalog volume. A separate ingestion pipeline writes the target streaming tables.

### Q4. What is the recommended destination for synchronizing ingested data pipelines in Databricks?
- External cloud storage
- Local disk
- DBFS
- **Unity Catalog (catalog and schema)** ✅

**Why:** Pipelines should write to a UC catalog/schema for governance, lineage and access control. DBFS / local disk are legacy or not recommended.

### Q5. Auto Loader automatically supports which capability as new columns appear in the data?
- Data lineage tracking
- **Schema evolution** ✅
- Table compression
- Time travel

**Why:** `cloudFiles.schemaEvolutionMode` (default `addNewColumns`) evolves the schema stored in `cloudFiles.schemaLocation`; non-matching data can go to `_rescued_data`.

### Q6. One column contains JSON stored as a string. You want flexible nested-field queries, schema evolution and good performance. Best approach?
- **Store the column using the VARIANT data type and query nested fields as needed** ✅
- Split the JSON into multiple STRING columns during ingestion
- Leave the column as a plain STRING and parse JSON manually in each query
- Convert the column to a fixed STRUCT with all expected fields defined upfront

**Why:** VARIANT stores semi-structured data in an efficient binary format with no fixed schema; query with `col:field.subfield`. STRUCT is rigid, STRING is slow.

### Q7. What type of table does CREATE TABLE AS (CTAS) create by default?
- Hive table
- Parquet table
- CSV table
- **Delta table** ✅

**Why:** Delta is the default table format on Databricks unless `USING` says otherwise.

### Q8. Which is a key benefit of using Lakeflow Connect for data ingestion?
- It only supports streaming data
- **It provides scalable and simplified ingestion from various data sources** ✅
- It does not support cloud object storage
- It requires manual schema mapping for every table

**Why:** Managed connectors for databases, SaaS apps and files, with incremental loads and schema evolution — batch and streaming.

### Q9. MERGE INTO a Delta target where the source may contain new columns — which statement handles this automatically?
```sql
MERGE WITH SCHEMA EVOLUTION INTO target t
USING source s
ON t.id = s.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```
✅ **`MERGE WITH SCHEMA EVOLUTION INTO`**

**Why:** Adds source columns missing from the target for that merge. A plain MERGE ignores/fails on new columns; `ALTER TABLE` first is manual; updating only `col1` misses new columns and inserts.

### Q10. Lakeflow Connect Managed Connectors are defined as being fully managed by whom?
- Cloud Provider
- Data Source Owner
- **Databricks** ✅
- Partner Connect

**Why:** Databricks builds/maintains the connector, the serverless compute, incremental ingestion and orchestration.

### Q11. CTAS is best suited for what kind of ingestion task?
- Complex Change Data Capture
- Scaling to millions of files
- **One-time, ad hoc ingestion** ✅
- Near real-time ingestion

**Why:** CTAS rebuilds the table each run with no file tracking. COPY INTO = repeated incremental batch; Auto Loader = millions of files / near real time; Lakeflow Connect / SDP = CDC.

### Q12. Semicolon-delimited CSVs with headers, malformed data to capture, and an enforced schema. Which `read_files()` call is correct?
```sql
SELECT * FROM read_files(
  "/path/to/files",
  format => "csv",
  sep => ";",
  header => true,
  schema => "order_id BIGINT, customer_email STRING, order_total DECIMAL(10,2)",
  rescuedDataColumn => "_rescued_data"
);
```
✅ **The option using `sep`, `header`, DDL `schema` and `rescuedDataColumn`**

**Why:** Schema must be DDL (`col TYPE`, not `col:TYPE`); option is `header`, not `headers`; `rescueColumn` / `enforceSchema` are not valid; the `delimiter` option omitted the rescued data column.

### Q13. What is the purpose of the rescued data column?
- To log ingestion errors
- To store duplicate records
- To store metadata about ingestion jobs
- **To handle records that don't match the schema of the target table** ✅

**Why:** `_rescued_data` captures type mismatches, extra columns and case mismatches as JSON (with source path) instead of dropping them or failing the load.

### Q14. Some data is already in cloud object storage; other data is in an external DB/SaaS system. Which connector types?
- Use managed connectors for both
- Use managed connectors for cloud storage, standard connectors for external systems
- **Use standard connectors for data already in cloud storage, and managed connectors for data in external systems** ✅
- Use standard connectors for both

**Why:** Standard connectors (Auto Loader, COPY INTO, `read_files`, CTAS) for storage Databricks can reach; managed connectors pull from databases and SaaS apps.

### Q15. Using the `_metadata` column when ingesting into Bronze, what can be extracted?
- File size and file permissions only
- File content and data schema information
- **File name, file modification time, and file path** ✅
- Only the file creation timestamp

**Why:** `_metadata` exposes `file_path`, `file_name`, `file_size`, `file_modification_time`, `file_block_start`, `file_block_length`.

### Q16. Which ingestion method re-processes all records every time the pipeline runs?
- Incremental Batch
- Declarative
- Streaming
- **Batch** ✅

**Why:** Traditional batch (CTAS, `spark.read`) re-reads the full source each run; the others track progress.

### Q17. What is the primary focus of the data stored in the Gold layer?
- Source system duplicates
- Unstructured raw files
- Incremental updates
- **Business level aggregations** ✅

**Why:** Gold holds curated, business-ready aggregates, KPIs and dimensional models for BI/ML.

### Q18. How is Partner Connect commonly used when ingesting data?
- To manually upload files into Unity Catalog volumes
- To replace built-in features like Auto Loader
- **To configure and launch partner ingestion tools that load data from external systems into Databricks** ✅
- To write custom Spark code for every external source

**Why:** One-click setup (connection, credentials, compute) for tools like Fivetran, Qlik, Rivery — complements built-in ingestion.

### Q19. For incremental batch ingestion, COPY INTO achieves efficiency by automatically doing what?
- Deleting source files
- Merging schemas manually
- Compacting small files
- **Skipping previously loaded files** ✅

**Why:** COPY INTO tracks loaded files, so re-runs are idempotent and only process new files.

### Q20. What is the recommended alternative to the legacy COPY INTO command for incremental ingestion (Auto Loader) from cloud storage?
- **CREATE STREAMING TABLE SQL** ✅
- Lakeflow Jobs
- MERGE INTO statements
- CREATE TABLE AS (CTAS)

**Why:** `CREATE OR REFRESH STREAMING TABLE ... AS SELECT * FROM STREAM read_files(...)` uses Auto Loader under the hood, in SQL.
