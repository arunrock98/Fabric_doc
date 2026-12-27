# Fabric_doc — Arunraj Selvaraj

**Senior Data Platform Engineer · Microsoft Fabric · Azure Synapse · SAP → OneLake**

Portfolio and working notes for building enterprise data platforms on Microsoft Fabric. Based in Mannheim, DE.

---

## Certifications

- **DP-700** — Microsoft Certified: Fabric Data Engineer Associate
- **DP-600** — Microsoft Certified: Fabric Analytics Engineer Associate

## About

10+ years in data, 4+ years hands-on with Microsoft Fabric and Azure Synapse. Currently Senior Data Platform Engineer at ABB AG (Mannheim), building the R&D unified OneLake program and event-driven Fabric workloads on top of SAP S/4HANA. Deep SAP FI-CO / CO-PA / CFIN background — I bridge the finance-domain-to-lakehouse gap that most Fabric projects underestimate.

- 🇩🇪 Germany permanent resident
- Languages: English (native), German (B1)

## Microsoft Fabric — what I build

| Area | Stack |
|---|---|
| Ingestion | Data Factory pipelines, Dataflows Gen2, mirroring, shortcuts, SAP CDC events |
| Storage | OneLake, Lakehouse (Delta), Warehouse, medallion (bronze/silver/gold) |
| Compute | Spark / PySpark notebooks, T-SQL warehouse, KQL over Eventhouse |
| Streaming | Eventstream, Eventhouse, Data Activator (reflex rules) |
| Semantic | Direct Lake semantic models, DAX, RLS/OLS, Power BI reports |
| Governance | Domains, workspace roles, deployment pipelines, Purview lineage |
| DevOps | Git integration, deployment pipelines, Azure DevOps YAML, fabric-cli |

## Signature work

- **Unified OneLake for R&D at ABB** — domain design, workspace layout, shortcut strategy across sources; replaces siloed Synapse warehouses.
- **8 financial data models** — GR/IR, Credit, Dispute, AP, AR, Controlling / Cost Accounting, OTD, Inventory — designed on Fabric medallion with Direct Lake serving Power BI.
- **Event-driven Fabric POCs** — AP/AR invoice monitoring and IoT telemetry via SAP CDC events → Eventstream → Data Activator alerts.

## What's in this repo

This is a living reference — patterns and code snippets I use often on Fabric projects.

- [`AI Use Cases/`](AI%20Use%20Cases/README.md) — end-to-end blueprints (credit-block release agent; real-time sensor analytics & hybrid search on Tiger Cloud)
- [`ai/`](ai/README.md) — AI on Fabric: Data Engineer Digital Twin (Copilot Studio, Teams, MCP), document understanding, Claude with Fabric and Power BI
- [`process-mining/`](process-mining/README.md) — process mining for AI agent operations on the OCEL 2.0 standard
- [`sap-to-fabric/`](sap-to-fabric/README.md) — SAP ECC / S/4HANA → OneLake ingestion options, modelling and common pitfalls
- [`semantic-models/`](semantic-models/README.md) — star schema, DAX measures, Direct Lake trade-offs, RLS patterns
- [`governance/`](governance/README.md) — domain, workspace and access-control patterns
- [`performance/`](performance/README.md) — Fabric performance and cost tuning, metadata-driven ingestion
- [`databricks/`](databricks/README.md) — Databricks data engineering practice questions & answers (Lakeflow Connect, Jobs, Spark Declarative Pipelines, DevOps)

> Content is added as I extract reusable pieces from real work. Everything here is generic — no employer-specific data, schemas, or code.

## Contact

- **Email:** write2arunrajs@gmail.com
- **Location:** Mannheim, DE

---

_This repository is a personal knowledge base. Views expressed here are my own and do not represent my employer._
