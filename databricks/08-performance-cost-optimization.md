# 08 · Performance & Cost Optimization on Databricks

Photon coverage and Python UDFs, Query Profile reading, joins and skew, spill, data skipping and liquid clustering, caching on serverless, file layout, performance modes, billing system tables and cost attribution.

[← Back to index](README.md)

---

### Q1. A plain Python `udf(...)` on DBR 17.3 runs outside Photon with heavy serialization. Explanation and next step?
- Arrow-optimized UDFs are the default on 17.3, so the fallback has another cause
- A pandas UDF is slower than a pickled Python UDF
- An Arrow UDF runs fully inside Photon
- **A plain udf(...) is pickled row-at-a-time on 17.3, forcing the fallback, so use a built-in or useArrow=True** ✅

**Why:** Python can't run in Photon. Built-in SQL functions stay fully in Photon; Arrow / pandas UDFs batch columnar data but still run outside Photon.

### Q2. Which checks decide whether Genie Code's rewrite of a slow driver-side pandas job is correct?
- If it runs faster on one warm run, ship it
- Genie Code already validated the fix
- Genie Code's free DBU allowance makes cost irrelevant
- **Confirm the results are identical and the profile shows the work distributed in Photon with a lower task time** ✅

### Q3. 4 GB impressions table joined to a 6 MB metadata table shows large Exchanges on both sides. Better diagnosis and lever?
- Repartition both tables to a single partition
- Raise `spark.sql.shuffle.partitions` to 800
- **The small side is under the broadcast threshold, so broadcast the metadata table and drop the shuffle** ✅
- Force a BROADCAST hint on the 4 GB table

### Q4. Fix this cost-per-job query that joins `billing.usage` to `list_prices` on `usage_date = price_start_time` and sums `usage_quantity`?
- **Join on sku_name and cloud, keep the current price with `price_end_time IS NULL`, and multiply usage_quantity by `pricing.default`** ✅
- Sum usage_quantity alone (already dollars on serverless)
- The usage_date join is fine; just rename the column
- Filter `price_end_time IS NOT NULL`

```sql
SELECT u.usage_metadata.job_id,
       SUM(u.usage_quantity * p.pricing.default) AS list_cost_usd
FROM system.billing.usage u
JOIN system.billing.list_prices p
  ON u.sku_name = p.sku_name AND u.cloud = p.cloud AND p.price_end_time IS NULL
GROUP BY u.usage_metadata.job_id;
```

**Why:** usage_quantity is DBUs. For exact history, match usage time to the price window. Result is list price, not negotiated.

### Q5. Photon is enabled but a query is slow. What is true about Photon coverage?
- Photon must be turned on by hand on serverless
- The whole query is guaranteed to run in Photon
- Photon only accelerates writes
- **Enabling Photon does not guarantee full coverage, because operations like Python UDFs fall back to the standard engine for that operator** ✅

### Q6. `WHERE date_format(service_date, 'yyyy-MM') = '2026-03'` scans the whole table. Why, and what fixes it?
- The table needs daily partitions
- Stale stats; run ANALYZE TABLE
- **The date_format wrapper hides the raw values file stats compare, so filter the raw service_date by a range instead** ✅
- A BROADCAST hint pushes the filter down

```sql
WHERE service_date >= '2026-03-01' AND service_date < '2026-04-01'
```

### Q7. `CLUSTER BY AUTO` enabled; an hour later the layout looks unchanged. Explanation?
- AUTO requires listing candidate keys
- AUTO works without Predictive Optimization
- AUTO reclusters synchronously, so it failed
- **AUTO hands key choice to Predictive Optimization, so it needs a managed table with PO on and reclusters asynchronously** ✅

### Q8. Serverless shows `spilled_local_bytes = 0` but peak shuffle memory near the limit; the same logic spills on a fixed-memory classic cluster. Interpretation and durable fix?
- Serverless never spills; classic behavior is a bug
- **Peak shuffle memory is the precursor to spill, which is fixed by more memory per core, not more workers** ✅
- Set shuffle partitions to 200
- Add more workers to the classic cluster

**Why:** Spill is per-task memory pressure; more workers don't add memory per task. Use memory-optimized instances or smaller/more even partitions.

### Q9. Version B has much lower wall-clock than A, but both report nearly identical `total_task_duration_ms`. Conclusion?
- The equal task time is a reporting bug
- B is genuinely faster; ship it
- Turn on result reuse and report the warm time
- **The gap is disk-cache warming: A ran cold and B ran warm, so the equal task time is the honest signal** ✅

### Q10. A PySpark job calling `spark.sparkContext` and manipulating an RDD fails on serverless. Why?
- **Serverless requires Spark Connect compatible code, so sparkContext access and RDDs are not available there** ✅
- Serverless requires min/max worker counts
- Photon must be enabled by hand
- Serverless requires hive_metastore tables

### Q11. Cut the bill for a nightly serverless batch pipeline with a generous window. Correct reasoning about standard mode?
- Set the interactive notebook to standard mode
- **Standard mode applies to serverless jobs and pipelines, not notebooks, so set it on the scheduled pipeline** ✅
- Standard mode makes queries faster and cheaper
- Standard mode doesn't reduce the bill

### Q12. A rerun dashboard query returns instantly with no Query Profile. How to confirm which layer served it?
- `.cache()` before the first run caused it
- High `read_io_cache_percent` proves the result cache answered it
- The missing profile proves the optimizer cached the plan
- **In `system.query.history`, `from_result_cache` is true, so the remote result cache returned the result without executing** ✅

### Q13. A serverless usage policy with team / cost_center tags is created. What should the admin expect?
- It retroactively tags last month's usage
- **The policy tags new serverless usage going forward, not past usage and not classic compute** ✅
- Untagged serverless spend is dropped from billing
- It also tags the group's classic clusters

### Q14. Table partitioned by ingest_date, but analysts filter by device_id. Correct way to re-lay out with liquid clustering?
- **Recreate the table as clustered on device_id, since it cannot be both partitioned and clustered, then OPTIMIZE FULL** ✅
- Keep partitioning and add ZORDER BY (device_id)
- Partition by device_id instead
- Add CLUSTER BY while keeping partitioning

### Q15. One straggler task in a join; one popular merchant id plus many null merchant ids; DATA_SKEW insight fired. Most cost-effective first move?
- Provision a larger cluster
- Raise the shuffle partition count
- Add a skew join hint
- **Confirm AQE is on to split the oversized partitions, then filter out the null and junk merchant ids** ✅

**Why:** Cheapest first. More partitions don't split a single hot key; hints, salting or bigger compute only if skew remains.

### Q16. On serverless, `df.cache()` gives no speedup and `df.is_cached` stays False. What's happening?
- Switch to `spark.catalog.cacheTable()`
- Add one more `count()` to materialize it
- Provision more executor memory
- **Neither helps, because on serverless the DataFrame cache is a silent no-op and CACHE TABLE raises an error** ✅

**Why:** Persist reused intermediates to a Delta/temp table; the automatic disk cache handles repeated file reads.

### Q17. Query Profile: wall-clock ~90 s, aggregated task time ~12 min, Shuffle ~50%, then Grouping Aggregate, then Scan. Where to start?
- Scan is always first
- A larger warehouse to cut wall-clock
- **Shuffle holds the most aggregated task time, so target the data movement and the fan-out feeding it, not the wall-clock** ✅
- Task time above wall-clock is a defect

### Q18. A high-parallelism job writes thousands of tiny files to a plain Delta path. Current best practice?
- Repartition to one large file
- Partition by an hour column
- **Write to a Unity Catalog managed table, which self-tunes with optimized writes and lets Predictive Optimization compact asynchronously** ✅
- Nightly OPTIMIZE cron and hand-tuned `delta.targetFileSize`

### Q19. `collect()` pulls a large result to the driver for single-threaded pandas; driver dies with exit code 137 while executors idle. Correct fix?
- **Keep the work distributed with Spark-native functions and collect only the small final result to the driver** ✅
- Loop repeated `count()` calls to force parallelism
- Remove workers since executors are idle
- Increase the driver size

**Why:** Exit 137 = driver OOM. A bigger driver only delays the failure.

### Q20. Explode → join → `collect_list` on a nested exercise array causes EXPLODING_JOIN. Better pattern?
- **Use a higher-order function such as aggregate over the array, so rows are never exploded before the shuffle** ✅
- Provision a larger cluster
- Explode then immediately collect_list
- Wrap the explode in LATERAL VIEW

```sql
SELECT session_id,
       aggregate(exercises, 0D, (acc, e) -> acc + e.calories) AS total_calories
FROM workouts;
```
