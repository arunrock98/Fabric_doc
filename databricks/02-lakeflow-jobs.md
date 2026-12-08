# 02 · Deploy Workloads with Lakeflow Jobs

Tasks vs jobs, dependencies, triggers, parameters, control flow (If/Else, For Each), repair runs, compute, notifications.

[← Back to index](README.md)

---

### Q1. Fan-out pattern: one source task prepares data, several downstream tasks process it independently. How do the downstream tasks execute?
- They run sequentially after the source task completes
- They run before the source task to precompute results
- **They run in parallel after the source task completes, each depending on the same upstream task** ✅
- They must be combined into a single task

**Why:** Each downstream task has the source task in `depends_on`; once it succeeds, all start concurrently.

### Q2. Which three components constitute unified data engineering in Databricks Lakeflow?
- Jobs, MLflow, and Data Warehousing
- **Connect, Spark Declarative Pipelines, and Jobs** ✅
- Unity Catalog, Connect, and Processing Engine
- Connect, Storage, and Governance

**Why:** Connect = ingestion, Spark Declarative Pipelines (formerly DLT) = transformation, Jobs = orchestration. Unity Catalog governs underneath.

### Q3. File Arrival Triggers are ideal for jobs with what ingestion pattern?
- **Unpredictable or irregular data ingestion** ✅
- Consistent, hourly scheduling
- Manual data uploads only
- Highly predictable, daily batches

**Why:** The job fires when new files land in a monitored UC volume / external location. Predictable cadences use scheduled (cron) triggers.

### Q4. A parameter (e.g. `input_path`) should apply to all tasks by default unless overridden. Where do you set it?
- **In the job-level "Job parameters" section when configuring the job** ✅
- In each task's individual parameters
- In a global workspace configuration
- In the first task only

**Why:** Job parameters are pushed to every task (`{{job.parameters.input_path}}`, `dbutils.widgets.get`) and can be overridden per run.

### Q5. Comparing continuous vs scheduled execution, which component is unique to the Continuous Trigger?
- **Built-in retry management** ✅
- Manual run options
- Trigger status activation
- Cron expression setting

**Why:** Continuous jobs restart automatically and retry failures with exponential backoff (task retry policies can't be set). Cron is scheduled-only; Active/Paused and manual runs exist for both.

### Q6. When initiating a repair run for a failed task, which other tasks are automatically selected?
- Only the failed task itself
- All upstream tasks
- **The failed task and all its dependent downstream tasks** ✅
- All tasks in the job DAG

**Why:** Successful upstream tasks are not rerun — saves time and compute.

### Q7. Branch depending on upstream success/failure and repeat a task across iterations. Which capability?
- SQL warehouse task configurations
- Spark Declarative Pipeline refresh task and quality rules
- **Task orchestration logic, including conditional and iterative tasks** ✅
- Cluster policies and compute configuration

**Why:** If/else condition tasks and "Run if" dependencies for branching; For Each tasks for looping.

### Q8. What is the fundamental purpose of a For Each task?
- **Executing the same nested task multiple times per item in an input array** ✅
- Running tasks sequentially with no parallel execution
- Handling conditional branching logic
- Defining global parameters for all tasks

**Why:** Runs the nested task once per input item (passed as `{{input}}`), with configurable concurrency.

### Q9. What major drawback do job clusters have compared to serverless?
- **Start-up time** ✅
- Lack of Python support
- Higher operational cost
- Limited data governance

**Why:** Job clusters provision VMs per run (minutes); serverless starts in seconds from a warm pool.

### Q10. Ingestion → two parallel validation tasks → publish only if both validations succeed. How to configure publish?
- Remove dependencies and schedule separately
- Run if at least one dependency succeeds
- **Run if all dependencies succeed** ✅
- Run if any dependency completes

**Why:** Both validation tasks as dependencies + "Run if: All succeeded" (the default).

### Q11. When using dashboard tasks in Lakeflow Jobs, what is required?
- The dashboard must be private to the job creator
- The dashboard must use only real-time data sources
- **The dashboard must be published and connected to a SQL warehouse** ✅
- The dashboard must be created using Python notebooks only

**Why:** The task refreshes a published AI/BI dashboard on a selected SQL warehouse (optionally sending snapshots).

### Q12. How do Jobs and Tasks relate in a multi-step workflow?
- A task is optional if a job runs a pipeline
- A job performs computation, tasks only store configuration
- **A task defines an individual unit of work, while a job orchestrates and manages the execution of one or more tasks** ✅
- Jobs and tasks are interchangeable

**Why:** Tasks run notebooks / pipelines / SQL / scripts; the job manages the DAG, triggers, parameters, retries and notifications.

### Q13. Which parameter setting supports advanced orchestration (looping, conditional execution) for a specific unit of work?
- **Task Parameters** ✅
- Notification settings
- Job Parameters
- Global Environment Variables

**Why:** Task-scoped values feed For Each iterations (`{{input}}`) and If/else comparisons (including upstream task values).

### Q14. How does the dynamic nature of the If/Else task enhance job pipelines?
- Reduces the overhead of managing task parameters
- Simplifies data governance setup
- **Makes the workflow adaptable and responsive to actual results** ✅
- Eliminates the need for clustering

**Why:** Evaluates a runtime value (parameter or upstream task value) and routes to the true/false branch.

### Q15. Notifications in Lakeflow Jobs can be triggered in which scenarios?
- Only when the Spark UI detects an error
- **When the task begins, completes, or fails** ✅
- Only upon job failure
- Only upon manual intervention

**Why:** Start / success / failure, plus duration warnings and streaming backlog thresholds — via email, Slack, Teams, PagerDuty, webhooks.

### Q16. What is the main purpose of Lakeflow Jobs?
- Writing SQL and Spark transformations
- **Orchestrating and automating end-to-end data, analytics, and AI workflows** ✅
- Managing workspace users and permissions
- Building interactive dashboards

### Q17. In its simplest form, what is the minimum structure for a valid job?
- At least two tasks so dependencies can be defined
- A notebook and a SQL task combined
- A pipeline and a dashboard
- **A single task that defines the work to execute** ✅

### Q18. Scheduled production job, no always-on cluster, compute should shut down after completion. Best compute?
- Interactive Clusters
- All-Purpose Cluster
- SQL Endpoint
- **Job Clusters** ✅

**Why:** Created at run start, terminated at run end, billed at the lower jobs-compute rate.

### Q19. What is required before using a SQL query file in a Lakeflow Job task?
- **The query file must be saved in the workspace** ✅
- The query must be optimized for performance
- The query must be less than 1000 characters
- The query must use only SELECT statements

**Why:** The SQL task points to a `.sql` file in the workspace or a Git folder and runs on a SQL warehouse; DDL/DML are allowed.

### Q20. Business-critical serverless job must start fast and minimize runtime; higher cost is acceptable. Best action?
- Schedule the job to run less frequently
- Disable autoscaling to reduce overhead
- **Enable Performance Optimized mode for the serverless job** ✅
- Switch to an interactive cluster

**Why:** Performance optimized = faster start-up and execution at higher cost; Standard = cheaper but slower.
