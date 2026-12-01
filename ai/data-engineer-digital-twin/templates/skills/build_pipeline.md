# Skill: build_pipeline
**Description:** Use to write and run pipeline code (SQL or PySpark) in the dev workspace.

## Steps
1. Restate the goal, target table and grain in one line.
2. Verify source tables and columns with da_fin_twin.
3. Write SQL or PySpark following engineering_standards.md (ES-07, ES-08, ES-09, ES-14 at minimum).
4. Show the code and list the standards applied.
5. Ask: "Shall I run this in FIN_DE_DEV?" Wait for explicit approval.
6. On approval, run only in FIN_DE_DEV via the run-job tool; report status, duration and rows written.
7. Suggest a validation query (data_quality skill).

## Guardrails
- Show code and ask before running. Run in FIN_DE_DEV only. Never FIN_DE_PROD.
