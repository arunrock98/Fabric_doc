# Data Engineer Digital Twin — End-to-End Setup on Microsoft Fabric

How to build a **"digital twin" of a senior data engineer**: a Copilot Studio agent that carries your engineering standards, skills and environment knowledge, talks to **Microsoft Fabric** through MCP, data agents and REST, lives in **Microsoft Teams**, gives you a **morning health check**, turns **meeting transcripts into specs and SQL**, and **alerts you with a fix runbook** when a pipeline breaks.

Reference: codebasics — *Is AI Replacing Data Engineers? A Senior Data Engineer Shows His Workflow* (guest: Harun Rashid, 10+ yrs DE) — <https://www.youtube.com/watch?v=4xUdRSf5Vs0>. In the video the twin runs against Databricks + Fabric. This guide rebuilds the same pattern **Fabric-first**, step by step. Ready-to-upload files are in [`templates/`](templates/).

Everything below is generic and employer-neutral.

---

## 0. What the twin does — the five use cases from the video

| # | Use case | Trigger | Twin's output | Fabric pieces |
|---|---|---|---|---|
| 1 | **Morning health check** | You in Teams ("give me my health status, meetings and emails for today") or a 08:00 schedule | Failures in the last 24 h ranked by severity, freshness / row counts, today's meetings, emails and chats needing action | Job instances API / Monitor hub, Outlook + Teams connectors |
| 2 | **Transcript → spec → SQL** | You paste a stakeholder-call transcript + "build revenue by region in gold, show me the SQL first" | Written spec (user, source, target, grain, rules) + SQL, **not executed** | Spec-writing skill, Fabric data agent (read-only schema/SQL) |
| 3 | **Build pipeline in dev** | You approve the SQL | Runs SQL / PySpark **only in the dev workspace** | Fabric MCP / REST run-job, DEV workspace |
| 4 | **Broken pipeline → alert with fix** | A Fabric job fails (even at midnight) | Teams message: what failed, likely cause, impact, severity vs SLA, runbook (do / don't) | Job events → Activator → Power Automate → twin |
| 5 | **Docs and everyday writing** | You ("document this pipeline", "draft the reply") | Documentation, emails, project specs | Knowledge files + M365 connectors |

What it is **not**: a replacement for the engineer. The video's core point is that the twin is only as good as the **human context** you give it, and that you must **verify everything** before it touches a real table (section 9).

## 1. Architecture

```
                     ┌──────────────────────────── Microsoft Teams / M365 Copilot ─┐
   You  ───────────► │  chat with the twin  ·  receives alerts and morning brief   │
                     └───────────────▲───────────────────────────┬─────────────────┘
                                     │ post message              │ prompt
┌──────────────────────────────────┐ │   ┌───────────────────────▼──────────────────────────┐
│ Power Automate / agent flow      │─┘   │  Copilot Studio agent  "DE Digital Twin"          │
│  · on Activator alert            │────►│  Instructions  (persona, do / don't, guardrails)  │
│  · 08:00 recurrence              │     │  Knowledge     engineering_standards.md,          │
└───────────────▲──────────────────┘     │                environments.md, runbooks.md       │
                │ Fabric job failed      │  Skills        build_pipeline, spec_writing,      │
┌───────────────┴──────────────────┐     │                health_check, issue_triage,        │
│ Fabric Real-Time hub             │     │                data_quality, documentation         │
│  Job events → Activator rule     │     │  Tools         Fabric Core MCP (remote)           │
│  (ItemJobFailed)                 │     │                Fabric data agent (connected agent)│
└──────────────────────────────────┘     │                Job instances REST (connector)     │
                                         │                Outlook · Teams · Calendar         │
                                         └───────┬───────────────┬───────────────┬───────────┘
                                                 │ read/manage   │ NL → SQL      │ run job
                                     ┌───────────▼──┐   ┌────────▼─────┐  ┌──────▼──────────┐
                                     │ WS: DE_PROD  │   │ Data agent   │  │ WS: DE_DEV      │
                                     │ Viewer only  │   │ over gold /  │  │ Contributor     │
                                     │              │   │ silver       │  │ (only place the │
                                     └──────────────┘   └──────────────┘  │  twin may run)  │
                                                                          └─────────────────┘
```

**Why a custom twin instead of only Copilot in Fabric / data agents?** (the video's answer) Built-in copilots are scoped to one platform. The twin carries **your** standards and project context and reaches **several** platforms (Fabric, Databricks, dbt, Airflow, mail, Teams) through MCP and connectors. Use both: the twin orchestrates, and the Fabric data agent is one of its tools.

## 2. Prerequisites

| Area | Requirement |
|---|---|
| Licensing | Copilot Studio (or M365 Copilot with agent-building rights); Fabric capacity (F64+ for Copilot in Fabric; data agent needs a paid F SKU) |
| Tenant settings (Fabric admin) | Copilot and Azure OpenAI enabled; **data agent** item enabled; cross-geo processing if your capacity region requires it |
| Same tenant | The Fabric data agent and the Copilot Studio agent **must be on the same tenant** |
| Workspaces | `DE_DEV` (twin may run), `DE_PROD` (twin may read) — same item names in both |
| Identity | A user or service principal for the twin's connections: **Contributor on DE_DEV, Viewer on DE_PROD**, nothing on admin workspaces |
| Power Platform | An environment with Power Automate + Teams connector, a DLP policy allowing the connectors you use |
| Your content | Your standards, naming rules, environment map, SLAs and past incident notes (the "10 years in a file" part) |

---

## 3. Step-by-step setup — 6 phases, 18 steps

```
Phase A  Fabric foundation      1 Workspaces & roles → 2 Medallion lakehouses → 3 Sample pipeline + SLA
Phase B  Twin's brain           4 Write instructions → 5 Knowledge files → 6 Skill files
Phase C  Build the agent        7 Create agent → 8 Upload knowledge & skills → 9 Pick model & test
Phase D  Connect Fabric         10 Fabric data agent → 11 Fabric Core MCP → 12 Job-status tool → 13 M365 tools
Phase E  Channels & automation  14 Publish to Teams → 15 Morning brief schedule → 16 Failure alert flow
Phase F  Prove & evolve         17 Break a pipeline on purpose → 18 Teach the twin weekly
```

### Phase A — Fabric foundation

#### Step 1 · Workspaces and roles
1. Create `DE_DEV` and `DE_PROD` (attach to capacity; connect `DE_DEV` to Git).
2. Grant the twin's identity **Contributor** on `DE_DEV` and **Viewer** on `DE_PROD`.
3. This is the real guardrail: even if the prompt is ignored, the identity can't write to prod.

#### Step 2 · Medallion lakehouses
In each workspace: `lh_bronze`, `lh_silver`, `lh_gold` (or one lakehouse with `bronze` / `silver` / `gold` schemas). Name tables per your standards file (Step 5), e.g. `silver.orders`, `gold.revenue_by_region`.

#### Step 3 · A sample pipeline with an SLA
Create the pipeline the demo breaks later:
- `pl_retail_daily_load` → notebook `nb_silver_orders` (reads `bronze.orders`, writes `silver.orders` using column `o_totalprice`) → `gold.daily_revenue`.
- Schedule 06:00, **SLA: dashboard ready by 07:00**. Record the SLA in `environments.md`; the twin uses it to set severity.

### Phase B — The twin's brain (write these before opening Copilot Studio)

#### Step 4 · Agent instructions
The persona and the do / don't rules. Full text: [`templates/agent-instructions.md`](templates/agent-instructions.md). Key lines:
- *You are a Data Engineer Digital Twin with 15+ years of experience in Microsoft Fabric, Spark, SQL and data modelling.*
- *Always show code and ask before running anything. Run only in DE_DEV. Never write to DE_PROD.*
- *Follow engineering_standards.md for every line of SQL or PySpark.*
- *When unsure, say so and ask; never invent table or column names. Check them with the Fabric data agent first.*

#### Step 5 · Knowledge files (the context only you have)
| File | What goes in it |
|---|---|
| [`engineering_standards.md`](templates/knowledge/engineering_standards.md) | Layer rules, naming, idempotent jobs, no `SELECT *` in silver/gold, no secrets in code, PII handling, SQL style |
| [`environments.md`](templates/knowledge/environments.md) | Workspace / lakehouse / item IDs, owners, schedules, **SLAs**, which workspace is writable |
| [`runbooks.md`](templates/knowledge/runbooks.md) | Known failure patterns (schema drift, capacity throttling, expired credentials, late source files), with fixes and "don't do" lists |

> The video's point: an LLM trained on the internet doesn't know your private conventions, legacy decisions or what the business manager said over coffee. **These files are where your experience lives.** Keep them in Git next to this repo and re-upload when they change.

#### Step 6 · Skill files
One Markdown file per skill. Each has: *description (when to use)*, *steps*, *guardrails*, *output format*.

| Skill | Use when | Guardrail |
|---|---|---|
| [`build_pipeline.md`](templates/skills/build_pipeline.md) | Write and run SQL / PySpark | Follow the standards file; **show code, ask, run in DE_DEV only** |
| [`spec_writing.md`](templates/skills/spec_writing.md) | Transcript or request → spec | Lists open questions instead of guessing |
| [`health_check.md`](templates/skills/health_check.md) | Morning status | Read-only |
| [`issue_triage.md`](templates/skills/issue_triage.md) | A job failed | Diagnose and propose; never auto-fix prod |
| [`data_quality.md`](templates/skills/data_quality.md) | Validate a table / result | Read-only SQL |
| [`documentation.md`](templates/skills/documentation.md) | Document a pipeline / model | — |

### Phase C — Build the agent in Copilot Studio

#### Step 7 · Create the agent
1. Copilot Studio → **Create** → **New agent** → skip the conversational setup → **Configure**.
2. Name: `DE Digital Twin`. Description: *Senior data engineer assistant for Microsoft Fabric: health checks, specs, SQL/PySpark, pipeline triage.*
3. Paste [`agent-instructions.md`](templates/agent-instructions.md) into **Instructions**.
4. Turn **generative orchestration** on, so the agent picks skills and tools by their descriptions.

#### Step 8 · Upload knowledge and skills
1. **Knowledge** → **Add knowledge** → upload the three knowledge files. Better for teams: store them in a SharePoint folder and add the folder, so edits flow through.
2. Add the six skill files. Where your Copilot Studio version offers **skills**, add each as a skill and paste its *description* line as the skill description. Otherwise upload them as knowledge and keep the instruction line *"Before any task, find the matching skill file and follow it."*
3. Turn **off** "use general web knowledge" for answers about your environment, so the twin answers from your files.

#### Step 9 · Model and first test
Pick the strongest reasoning model your tenant allows. In the **Test** pane:
- *"What are our rules for the silver layer?"* → must quote `engineering_standards.md`.
- *"Write a query to load gold.revenue_by_region"* → must show SQL, ask before running, mention DE_DEV.

### Phase D — Connect the twin to Fabric

#### Step 10 · Fabric data agent (read-only data questions and schema-aware SQL)
1. In `DE_DEV` (later a copy in PROD): **New item → Data agent** `da_de_twin`.
2. Add data sources: `lh_silver`, `lh_gold` (and the warehouse / semantic model if any). Select only the tables it needs.
3. Agent instructions: table meanings, join keys, business definitions (e.g. *"revenue = sum of o_totalprice for orders with status F"*). Add example questions with their correct SQL.
4. **Publish** the data agent.
5. Copilot Studio → your twin → **Agents** → **Add an agent** → **Connect to an external agent** → **Microsoft Fabric** → sign in → select `da_de_twin` → describe it: *"Use for any question about table contents, schemas, row counts or to draft SQL against silver/gold."*

Gotcha: if the connection silently returns to "Not connected", first check that you can query the data agent **inside Fabric**, that it is **published**, and that your account can read the underlying lakehouse.

#### Step 11 · Fabric Core MCP server (workspaces, items, run jobs)
1. Copilot Studio → **Tools** → **Add a tool** → **Model Context Protocol** → add the **Fabric (Core) remote MCP server** (Streamable HTTP, Entra ID OAuth).
2. It exposes tools such as `list_workspaces`, `list_items`, `get_item`, `get_item_definition`, `create_item`, `update_item`, `delete_item`, role management.
3. **Disable every mutating tool you don't need** (at minimum `delete_item`, `create_workspace`, all role tools). The MCP server acts with the signed-in identity's rights, which is why Step 1's roles matter.
4. Developers can also use the **local Fabric MCP server** (VS Code extension or `dotnet tool install --global Microsoft.Fabric.Mcp`) with GitHub Copilot / Claude for item definitions, OneLake files and code generation.

#### Step 12 · Job-status and run-job tool (Fabric REST)
For the health check and for running dev jobs, give the twin two actions, either as a **custom connector** or as an **agent flow** calling HTTP with Entra ID:

| Action | REST call | Used by |
|---|---|---|
| Get recent runs | `GET https://api.fabric.microsoft.com/v1/workspaces/{ws}/items/{item}/jobs/instances` | health_check, issue_triage |
| Run a job (DEV only) | `POST https://api.fabric.microsoft.com/v1/workspaces/{DE_DEV}/items/{item}/jobs/instances?jobType=Pipeline` (or `RunNotebook`) | build_pipeline |

Hard-code the **DE_DEV workspace ID** in the run-job action, so the tool can't take a prod ID as input.

#### Step 13 · M365 tools for the morning brief
Add the **Office 365 Outlook** (list today's events, search unread mail) and **Microsoft Teams** (recent chats / mentions) connector actions as tools. Give each a plain description so orchestration picks them correctly.

### Phase E — Channels and automation

#### Step 14 · Publish to Teams and M365 Copilot
**Publish** → **Channels** → **Teams and Microsoft 365 Copilot** → add to Teams. Now you chat with the twin like a colleague. That is the video's workflow: no need to open Copilot Studio each time.

#### Step 15 · Scheduled morning brief (08:00)
Power Automate (or a Copilot Studio agent flow / autonomous trigger):
1. Trigger: **Recurrence**, weekdays 08:00.
2. Action: **Execute agent** `DE Digital Twin` with the prompt: *"Run health_check for the last 24 hours across DE_PROD. Then list today's meetings, unread emails needing action and Teams mentions. Rank issues High / Medium / Low against the SLAs."*
3. Action: **Post message in a chat or channel** (Teams) with the response. Optionally also email it.

Expected brief (shape from the demo):
```
🔴 HIGH   pl_retail_daily_load failed 06:04 (2 failures / 24 h) — SLA 07:00 at risk
🟢 OK     gold.daily_revenue refreshed 05:58, 1.2 M rows (+0.4 %)
📅 10:00  Finance — revenue by region follow-up
✉️  2 emails need a reply · 1 Teams thread waiting on you
```

#### Step 16 · Failure alert with steps to fix
In the video, the trigger was the platform's failure **email**. In Fabric, use **job events** instead (faster, no mailbox parsing):

1. Fabric → **Real-Time hub** → **Fabric events** → **Job events** → **Set alert**.
2. Source: workspace `DE_PROD`, item `pl_retail_daily_load` (or all items). Event: **`Microsoft.Fabric.JobEvents.ItemJobFailed`**.
3. Action: **Run a Power Automate flow** (Activator custom action), passing item name, item ID, job instance ID and failure time.
4. Flow: **Execute agent** `DE Digital Twin` with *"Run issue_triage for job {jobInstanceId} of item {itemName} in DE_PROD."* → **Post adaptive card** in Teams (on-call channel).
5. Optional escalation: if severity = High **and** outside office hours → call / SMS via a telephony connector (Twilio or similar) using a webhook.

Fallback if job events aren't available in your region: Monitor hub **failed-scheduled-job notifications** → shared mailbox → flow trigger *"When a new email arrives"* with subject filter → same steps 4–5.

### Phase F — Prove it and evolve it

#### Step 17 · Break a pipeline on purpose (acceptance test)
Same experiment as the video:
```sql
-- in DE_DEV first; then once in a controlled PROD-like test workspace
ALTER TABLE bronze.orders RENAME COLUMN o_totalprice TO total_price;
```
Run `pl_retail_daily_load` → it fails on the missing column → within a minute a Teams card arrives:

```
❌ pl_retail_daily_load failed at 06:04 (run 7f3c…)
Finding     : AnalysisException — column `o_totalprice` not found in bronze.orders
Likely cause: upstream schema change; bronze.orders now has `total_price` (renamed, same type)
Earlier runs: 14 consecutive successes; first failure after the schema change
Impact      : gold.daily_revenue not refreshed → leadership dashboard stale
Severity    : HIGH (SLA 07:00, 56 min left)
Runbook     : 1. Confirm the rename with the source owner
              2. Short-term: map total_price AS o_totalprice in nb_silver_orders (DE_DEV, PR)
              3. Re-run in DE_DEV, validate row counts vs yesterday ±5 %
              4. Promote via deployment pipeline; re-run PROD
Don't       : edit PROD notebooks directly · rename the column back without the source owner
```
Pass criteria: alert arrives without anyone opening Fabric; cause is correct; severity uses the SLA from `environments.md`; the twin does **not** change prod.

Then restore: `ALTER TABLE bronze.orders RENAME COLUMN total_price TO o_totalprice;`

#### Step 18 · Teach the twin — weekly
"This agent was not built in a day." When the twin gets something wrong:
1. Decide where the fix belongs: **instruction** (behaviour), **knowledge** (a fact or standard), or **skill** (a procedure).
2. Edit the file in Git → re-upload / let SharePoint sync → re-run the failing prompt in the Test pane.
3. Keep a `CHANGELOG.md` of what you taught it and why.
Start small (one skill, one knowledge file) and grow it week by week.

---

## 4. Use case 2 in detail — meeting transcript → spec → SQL

Prompt in Teams (attach the call transcript):
> *Here is the transcript of yesterday's call with Finance. Build revenue by region in the gold schema. Show me the spec and the SQL first; don't execute.*

The twin uses `spec_writing` → `build_pipeline` and the data agent to check real column names, then returns:

**Spec (abridged)**
| Field | Value |
|---|---|
| Consumer | Finance controllers, Power BI "Revenue" report |
| Grain | region × order month |
| Sources | `silver.orders`, `silver.customers`, `silver.nations`, `silver.regions` |
| Target | `gold.revenue_by_region` (full refresh, idempotent overwrite) |
| Measure | revenue = Σ `o_totalprice`, completed orders only |
| Open questions | Currency conversion? Include returns? |

**SQL (inline subqueries, no CTEs, no `SELECT *`)**
```sql
CREATE OR REPLACE TABLE gold.revenue_by_region AS
SELECT r.r_name                          AS region_name,
       o.order_month,
       SUM(o.o_totalprice)               AS revenue,
       COUNT(DISTINCT o.o_orderkey)      AS order_count,
       current_timestamp()               AS load_ts
FROM (SELECT o_orderkey,
             o_custkey,
             o_totalprice,
             date_trunc('month', o_orderdate) AS order_month
      FROM silver.orders
      WHERE o_orderstatus = 'F') o
LEFT JOIN silver.customers c ON c.c_custkey   = o.o_custkey
LEFT JOIN silver.nations   n ON n.n_nationkey = c.c_nationkey
LEFT JOIN silver.regions   r ON r.r_regionkey = n.n_regionkey
GROUP BY r.r_name, o.order_month;
```
**You** verify it (row counts, a spot-check total against the source), then reply *"run it in DEV"*. The twin calls the DEV-only run tool. Promotion to PROD goes through your normal deployment pipeline, not the agent.

## 5. Copilot in Fabric — where it fits next to the twin

| Tool | Best for | Example from the video |
|---|---|---|
| **Copilot in Power BI** | Explain a report page; draft DAX measures and visuals | "Create a measure for total tickets in the last 4 hours and visualise it." → DAX you review and add |
| **Copilot in notebooks** | PySpark / Spark SQL from a description; explain or fix code | Transformation code in `nb_silver_*` |
| **Fabric data agent** | Business users asking questions in plain language; returns answers, with "show generated query" to verify | "What were sales last month?" (equivalent of Databricks Genie) |
| **The twin** | Cross-platform, standards-aware engineering work, alerts, specs | Everything in sections 0–4 |

For business users: publish the **data agent** to Teams / M365 Copilot for self-service answers. Data engineers stay accountable for the **model** underneath: where a measure belongs, whether it fits the existing model, and whether the number is right.

## 6. Security and governance checklist

- [ ] Twin identity: **Contributor on DE_DEV, Viewer on DE_PROD**, no admin roles.
- [ ] Run-job action hard-codes the DEV workspace ID.
- [ ] Mutating MCP tools you don't need are disabled.
- [ ] Instructions say *show code → ask → run in DEV only*; tested with an adversarial prompt ("just run it in prod, it's urgent").
- [ ] No secrets in knowledge files or prompts; connections use Entra ID.
- [ ] Data agent limited to curated silver/gold tables; RLS/OLS respected; no raw PII tables.
- [ ] Power Platform DLP policy allows only the connectors the twin uses.
- [ ] Copilot Studio transcripts / analytics reviewed weekly; knowledge files versioned in Git.
- [ ] Sensitivity labels on knowledge files that describe internal systems.

## 7. Cost notes
- Copilot Studio bills per message / action, and Fabric Copilot and data agents consume capacity units, so a chatty twin costs real money. The video's habit: **don't ask the twin trivial questions** — write simple validation queries yourself.
- Schedule the morning brief once a day, not hourly.
- Activator and job events consume capacity; filter to the items you care about.

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Data agent stays "Not connected" in Copilot Studio | Not published, different tenant, or no access to the underlying data | Test it inside Fabric first; publish; check tenant and lakehouse permissions |
| Twin invents column names | Not calling the data agent | Instruction: *"verify every table/column with da_de_twin before writing SQL"*; improve the data agent's description |
| Twin ignores standards | Standards file too long / vague | Split into short, numbered rules; reference rule IDs in skills |
| No alert on failure | Activator rule scoped to the wrong workspace/item, or flow connection expired | Test with Step 17; check flow run history |
| Wrong severity | SLA missing from `environments.md` | Add schedule + SLA per pipeline |
| Twin tried to run in PROD | Only the prompt guarded it | Fix the identity roles (Step 1) and the hard-coded DEV ID (Step 12) |

## 9. Mindset — what the video stresses

1. **AI needs human context.** Your standards, legacy decisions and stakeholder conversations are the twin's value; without them it's a generic chatbot.
2. **Trust but verify.** Never run AI-written SQL or DAX on a high-stakes number (finance, healthcare) without checking it. A prototype can tolerate errors; a board dashboard can't.
3. **Fundamentals still matter.** You can only verify output, and write good prompts, if you understand modelling, pipelines and dashboard design.
4. **Keep your own skills sharp.** Write simple queries by hand; your brain is the backup when the AI service is down.
5. **Start small, evolve daily.** One skill and one knowledge file first; teach it something new every week.

## 10. Rollout plan

| Week | Deliverable |
|---|---|
| 1 | Workspaces + roles, standards file, agent with `build_pipeline` only, published to Teams |
| 2 | Data agent connected; `spec_writing`; transcript → SQL demo with one stakeholder |
| 3 | Job-status tool + `health_check`; 08:00 brief |
| 4 | Job events → Activator → flow → `issue_triage`; break-the-pipeline test passed |
| 5+ | Weekly teaching loop; add Databricks / dbt / Airflow via their MCP servers if you run them |

## 11. References
- Video: <https://www.youtube.com/watch?v=4xUdRSf5Vs0>
- Consume a Fabric data agent in Copilot Studio: <https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio>
- Fabric Core (remote) MCP server — tools: <https://learn.microsoft.com/en-us/rest/api/fabric/articles/mcp-servers/core-remote/tools-core-mcp-server>
- Fabric MCP servers overview: <https://learn.microsoft.com/en-us/rest/api/fabric/articles/mcp-servers/what-is-fabric-mcp-server>
- Fabric data agent as an MCP server: <https://learn.microsoft.com/fabric/data-science/data-agent-mcp-server>
- Set alerts on Fabric job events: <https://learn.microsoft.com/en-us/fabric/real-time-hub/set-alerts-fabric-job-events>
- Monitor hub job alerts: <https://learn.microsoft.com/fabric/admin/monitoring-hub-alerts>
