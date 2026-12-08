# 05 · CI/CD with Declarative Automation Bundles (DABs)

Bundle structure, CLI commands (`init`, `validate`, `deploy`, `destroy`), variables (complex, lookup, precedence), targets and modes, environment isolation, testing pyramid.

[← Back to index](README.md)

---

### Q1. What does `databricks bundle destroy --auto-approve` do?
- It redeploys the bundle after clearing cached artifacts
- It validates the bundle and reports resources that would be deleted, but deletes nothing
- **It permanently deletes previously deployed jobs, pipelines, and artifacts without prompting for confirmation** ✅
- It removes only the local databricks.yml file, leaving deployed resources intact

**Why:** `destroy` removes everything the bundle deployed to that target (resources, files, state); `--auto-approve` skips the confirmation prompt. Local project files are untouched.

### Q2. Which CLI command checks the bundle configuration for correctness without deploying?
- `databricks bundle run`
- **`databricks bundle validate`** ✅
- `databricks bundle deploy`
- `databricks bundle destroy`

**Why:** Checks syntax, schema and variable references and shows the resolved configuration for the target (`-t`).

### Q3. Which file must exist at the root of a bundle project and contain at minimum the top-level `bundle` mapping?
- `resources.yml`
- `manifest.yaml`
- **`databricks.yml`** ✅
- `bundle_config.json`

**Why:** Exactly one `databricks.yml` at the root with `bundle: name: ...`; other YAML files are pulled in via `include:`.

### Q4. A variable holds structured cluster settings (map) in its default and fails validation. What makes it valid?
```yaml
variables:
  job_cluster:
    description: "Cluster settings for the batch job"
    type: complex
    default:
      spark_version: "15.4.x-scala2.12"
      node_type_id: "<node-type-id>"
      num_workers: 4
```
- Wrap the default values in quotation marks
- **Add `type: complex` to the variable definition** ✅
- Move the default block under the targets mapping
- Rename the variable to start with an underscore

**Why:** Variables are strings by default; maps/lists need `type: complex`. Use it as `new_cluster: ${var.job_cluster}`.

### Q5. Which command deploys the bundle specifically to the `stage` target?
- `databricks bundle deploy --target=stage --run`
- **`databricks bundle deploy -t stage`** ✅
- `databricks bundle stage deploy`
- `databricks bundle deploy stage`

**Why:** `-t` is short for `--target`. Running a job is a separate `databricks bundle run` command.

### Q6. Most efficient way to get the YAML for a job built in the UI?
- **Open the job, use the "View as code" option, and copy the YAML configuration** ✅
- Re-create the job from scratch in databricks.yml until the UI matches
- Export via the Jobs REST API and convert JSON to YAML by hand
- Run `databricks bundle validate`, which prints YAML for all existing jobs

**Why:** "View as code" shows the job's YAML ready for `resources.jobs`. CLI alternative: `databricks bundle generate job --existing-job-id <id>`.

### Q7. Which practice automatically releases every change that passes all tests to production with no manual approval?
- Continuous integration
- **Continuous deployment** ✅
- Continuous delivery
- Continuous monitoring

**Why:** CI = merge + automated tests; continuous delivery = always releasable with a manual gate to prod; continuous deployment = fully automatic to prod.

### Q8. Which behavior does production mode enforce that development mode does not?
- It enables concurrent job runs and disables deployment locks
- It prepends every job name with a `[dev username]` prefix
- It pauses all job schedules and triggers by default
- **It validates that the deployment's Git branch matches the target's configured branch and prevents cluster definition overrides** ✅

**Why:** `mode: production` checks `git.branch`, blocks `--compute-id` overrides and encourages service principals. The other options describe development mode.

### Q9. How does the course describe isolating DEV, STAGE and PROD in Databricks?
- Single shared catalog with separate Git branches as the only boundary
- One production workspace, manually deleting test tables after each run
- **Use multiple workspaces, multiple catalogs, or both, with one per environment** ✅
- Single workspace and catalog with notebook naming conventions

**Why:** Separate workspaces and/or UC catalogs per environment, enforced by permissions and workspace bindings.

### Q10. Which command initializes a new bundle from a Databricks default template?
- `databricks bundle scaffold default-python`
- **`databricks bundle init default-python`** ✅
- `databricks bundle create default-python`
- `databricks bundle new --template python`

**Why:** Generates `databricks.yml`, `resources/`, `src/`, `tests/`. Other templates: `default-sql`, `dbt-sql`, `lakeflow-pipelines`, or a custom template URL.

### Q11. Which mapping correctly matches test types to the testing pyramid?
- **Unit test = custom PySpark function; Integration test = notebook and pipeline interaction; System test = end-to-end workflow** ✅
- Unit = end-to-end workflow; Integration = notebook/pipeline interaction; System = PySpark function
- Unit = end-to-end workflow; Integration = PySpark function; System = notebook/pipeline interaction
- Unit = notebook/pipeline interaction; Integration = end-to-end workflow; System = PySpark function

**Why:** Base = many fast, cheap unit tests; middle = integration of components; top = few slow end-to-end system tests.

### Q12. Dev and stage tasks run on a shared classic cluster; production should run on Serverless without changing shared task definitions. How?
- **The production target omits the `existing_cluster_id` override, so tasks fall back to the default Serverless compute** ✅
- The CLI `--serverless` flag is passed only during the production deploy
- A separate production-only bundle hard-codes Serverless in every task
- Serverless is enabled by setting `mode: serverless` in the production target

**Why:** Shared tasks declare no compute; dev/stage targets add `existing_cluster_id`; with no override in prod, tasks run serverless.

### Q13. What does this lookup variable accomplish?
```yaml
variables:
  my_cluster_id:
    description: "Resolve the cluster ID from its name"
    lookup:
      cluster: "team-analytics-cluster"
```
- It validates that the cluster name matches the bundle name
- It pauses deployment until an admin approves the cluster
- **It resolves the named cluster to its ID and uses that ID as the variable's value** ✅
- It creates a new cluster named team-analytics-cluster during deployment

**Why:** Lookups resolve existing objects (clusters, warehouses, jobs, pipelines, service principals, policies, …) by name to their IDs; nothing is created.

### Q14. What format does a Declarative Automation Bundle use to specify resources and configuration?
- A Python wheel built during CI
- **YAML files driven through the Databricks CLI** ✅
- A Terraform HCL module maintained by administrators
- A JSON file processed only through the REST API

**Why:** `databricks.yml` plus included YAML, managed with `bundle validate / deploy / run / destroy`. The CLI translates YAML to API calls (currently via Terraform internally) — you never write HCL.

### Q15. In a standard bundle project, which folder contains unit and integration tests?
- `targets/`
- **`tests/`** ✅
- `resources/`
- `src/`

**Why:** `src/` = code, `resources/` = job/pipeline YAML, `tests/` = pytest tests, `databricks.yml` = root config incl. targets.

### Q16. A deployed job shows as `[dev jsmith] daily_ingest` with a dev tag, though the YAML says `daily_ingest`. Why?
- The CLI version was outdated and appended debugging information
- **The bundle was deployed to a target running in development mode** ✅
- The bundle used a lookup variable that renamed the job
- The production target enforced a required naming convention

**Why:** `mode: development` prefixes names with `[dev <user>]`, adds a `dev` tag, pauses schedules/triggers and allows concurrent runs.

### Q17. Why does `databricks bundle validate --var="target_catalog=kestrel_2_stage" -t stage` use `kestrel_2_stage` even though variables.yml sets a different default?
- Validation ignores all variable values
- Target configuration always overrides command-line values
- **Command-line `--var` values take precedence over environment variables, override files, target configuration, and defaults** ✅
- The `--var` flag permanently rewrites the default in variables.yml

**Why:** Precedence: `--var` → `BUNDLE_VAR_<name>` env vars → `.databricks/bundle/<target>/variable-overrides.json` → target `variables` → `default`. `--var` affects only that command.

### Q18. One bundle promoted across dev/stage/prod; each environment uses a different catalog and raw path; dev pins a cluster, prod specifies none. Which design principle is this?
- Each environment requires its own separate bundle
- **The same bundle and code are promoted across targets, with per-target overrides changing only environment-specific values** ✅
- Production must always reuse the exact compute defined in development
- Variables cannot be overridden per target, so values must be hard-coded

**Why:** "Build once, deploy many" — identical definitions, environment-specific variable and compute overrides per target.
