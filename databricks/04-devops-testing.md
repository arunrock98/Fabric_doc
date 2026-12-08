# 04 · DevOps Essentials for Data Engineering

Modular code, unit vs integration tests, pytest, `assertDataFrameEqual`, Git folders, environment parameterization, jobs as code (SDK / bundles).

[← Back to index](README.md)

---

### Q1. Main reason to break a PySpark ETL pipeline into smaller, reusable functions?
- It automatically improves performance by caching
- **It makes each piece of logic easier to test, debug, and maintain independently** ✅
- It reduces the number of Spark jobs submitted
- It prevents others from modifying shared code

### Q2. What is a Personal Access Token (PAT) used for when connecting Databricks Git Folders to GitHub?
- Grants Unity Catalog read access to GitHub files
- Encrypts notebook content before push
- Stores cluster configuration
- **Authenticates Databricks to perform Git operations (clone, push, pull) on GitHub on behalf of the user** ✅

**Why:** Saved under User Settings → Linked accounts (GitHub App / OAuth are alternatives).

### Q3. Difference between a unit test and an integration test in a data pipeline?
- Unit tests use pytest; integration tests must use unittest
- Unit tests run on the cluster; integration tests run locally
- **Unit tests verify individual functions in isolation with synthetic data; integration tests verify components work together in a realistic environment** ✅
- Unit tests check schema only; integration tests check row counts only

### Q4. Which scenario would integration testing catch that unit testing would NOT?
- Mapping returns 'Unknown' for null input
- Schema function returns IntegerType instead of DoubleType
- Renaming function lowercases instead of uppercases
- **A join condition that silently drops rows when moving from bronze to silver** ✅

**Why:** Only shows up with real data flowing between stages; the others are single-function bugs.

### Q5. Why use a small synthetic DataFrame (`spark.createDataFrame()`) in a unit test instead of reading a Delta table?
- Delta tables can't be read in pytest
- **Synthetic DataFrames isolate the test from external dependencies, making tests faster and environment-independent** ✅
- `assertDataFrameEqual` only works in-memory
- Reading Delta triggers a prohibited full scan in CI

### Q6. One large notebook does CSV → bronze/silver/gold. Best first step before adding CI unit tests?
- Switch everything to Spark SQL
- **Refactor the transformation logic into small reusable functions in a separate Python module imported by both the pipeline and the tests** ✅
- Run against production and compare row counts manually
- Add try/except around every cell

### Q7. Validate data-quality rules (no null keys, value ranges, row counts) on every run with minimal extra code. Best approach?
- Separate workflow re-reading each table with validation queries
- Re-run unit tests against production tables
- **Define expectations inside a declarative pipeline so rules are evaluated inline and visible in the pipeline UI** ✅
- Manual review in a notebook and a spreadsheet

### Q8. What happens when a test using `assertDataFrameEqual` runs with an intentionally wrong expected value?
- The test is skipped
- **The test raises an error showing exactly which values differ between actual and expected DataFrames** ✅
- The test passes silently
- The SparkSession terminates

**Why:** Raises `PySparkAssertionError` with a row/value diff.

### Q9. Same logic in dev/stage/prod, but different raw paths and catalogs. Best design?
- Hard-code prod paths and comment out lines locally
- Maintain three copies of the notebook
- **Parameterize with configuration variables (target environment, raw path) injected at deployment, keeping transformation logic identical** ✅
- One shared catalog with table-name prefixes

### Q10. Main advantage of creating a Workflow with the SDK or DABs vs the UI?
- SDK jobs bypass the REST API and run faster
- **The code can be version-controlled, parameterized, and run by CI/CD to recreate identical jobs across environments** ✅
- The SDK eliminates YAML for DABs
- SDK jobs auto-scale compute per environment

### Q11. Why name unit test functions with the `test_` prefix in pytest?
- Prevents accidental import by production code
- Non-prefixed functions aren't compiled
- Tells Spark to run on the driver only
- **pytest uses naming conventions to automatically discover and collect test functions** ✅

### Q12. Why put the gold-layer SQL aggregation inside a dedicated function instead of inline?
- Functions automatically cache results
- SQL can't run inline without a wrapper
- Inline SQL isn't supported by DLT
- **A function can accept catalog, schema, and table name as parameters, making the aggregation reusable across dev, stage, and prod** ✅

### Q13. Key drawback of Databricks Jobs with notebook tasks for integration testing vs SDP expectations?
- **Job-based tests need extra code for setup, dynamic parameter passing, and orchestration, increasing complexity** ✅
- Jobs can't read SDP Delta tables
- Job-based tests run on serverless only without UC volumes
- Jobs don't support notebook tasks on free tier

### Q14. In Lakeflow SDP, what are expectations used for?
- Define cluster size
- Configure the schedule
- **Enforce data quality rules on pipeline tables, with results captured in the pipeline event log** ✅
- Specify the target catalog

### Q15. Fast, deterministic unit test for a numeric → category mapping helper with no cloud storage dependency. Best approach?
- Write output to a temp table and spot-check with SQL
- Read a production silver sample and inspect visually
- **Build a small in-memory DataFrame with `spark.createDataFrame()` and a static expected DataFrame, then compare with `assertDataFrameEqual`** ✅
- Run the full bronze-to-gold pipeline

### Q16. Why prefer a function returning a PySpark `Column` expression over one returning a transformed DataFrame for mappings?
- Column expressions execute eagerly
- Returned DataFrames can't be written to Delta
- Column expressions handle nulls automatically
- **Column expressions are composable and lazily evaluated, reusable inside `withColumn` or `select`** ✅

### Q17. Multi-task job (tests, ETL, visualization) built by clicking in each environment; want PR reviews and identical deployments. Best option?
- Export job JSON to a wiki
- Screenshots attached to PRs
- **Define the job as code (asset bundle or Databricks SDK) so configuration is version-controlled and deployed consistently** ✅
- Separate UI jobs kept in sync manually

### Q18. Direct benefit of modularizing code in a team environment?
- Functions auto-parallelize across workers
- Fewer executor nodes, lower cost
- **Team members can work on separate modules without causing conflicts in shared code** ✅
- Eliminates the need for Git

### Q19. SDP uses a `target` config variable ('development', 'stage', 'production'). Main benefit?
- Selects the right Delta version for time travel
- Different cluster types per environment
- Enforces UC access controls to prevent wrong-catalog writes
- **The same pipeline code deploys to dev, stage, and prod by changing only configuration values, without modifying logic** ✅

### Q20. Role of the `src/` folder in a well-structured Databricks DevOps project?
- Holds only unit test files
- **Contains production source code and helper functions that are deployed and tested across environments** ✅
- Stores raw CSV inputs
- Temporary scratch space

**Why:** Typical bundle layout: `src/` (code), `tests/` (pytest), `resources/` + `databricks.yml` (config).

### Q21. `target_catalog` is defined only inside each target in `databricks.yml` (no top-level declaration) and validation fails. Which rule was violated?
```yaml
variables:
  user_name:
    default: labuser99
  catalog_dev:
    default: ${var.user_name}_1_dev
  catalog_prod:
    default: ${var.user_name}_3_prod
targets:
  development:
    variables:
      target_catalog: ${var.catalog_dev}
  production:
    variables:
      target_catalog: ${var.catalog_prod}
```
- Variables can only be referenced inside the resources mapping, never inside targets
- Nested variable references such as `${var.user_name}` are not allowed in defaults
- Target-level variables must be written in JSON, not YAML
- **A variable must have a default defined in the top-level variables mapping for a per-target override to work** ✅

**Why:** Bundle variables must be declared in the top-level `variables` mapping; targets can only override declared variables, not create new ones. Fix: add `target_catalog: { default: ${var.catalog_dev} }` at the top level.

### Q22. A bundle is deployed from within the Databricks workspace to the development target. The deploy succeeds and the job runs, but `.bundle/<bundle_name>/development/files` is empty. Why?
- The deployment failed silently and no files were actually deployed
- Development mode always deletes deployed files immediately after the run completes
- The bundle was missing a resources mapping, so nothing was included
- **Deploying from within the workspace used a source-linked deployment that references existing workspace files instead of copying them** ✅

**Why:** Workspace deployments to a development target are source-linked by default, so resources point to the original workspace source files instead of uploaded copies. Disable with `presets: source_linked_deployment: false`.
