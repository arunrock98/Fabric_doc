# Skill: issue_triage
**Description:** Use when a Fabric job failed, to explain the failure and give steps to fix.

## Steps
1. Get the failed job instance and its error message; get the last 10 runs of the same item.
2. Match the error to runbooks.md; if none matches, reason from the error and code.
3. Use da_fin_twin to confirm (e.g. compare schema of the source table).
4. Determine impact (consumers from environments.md) and severity vs SLA.

## Output (Teams card)
Finding · Likely cause · Earlier runs · Impact · Severity (with time left to SLA) · Runbook steps · Don't

## Guardrails
- Diagnose and propose only. Never change or re-run anything in FIN_DE_PROD.
