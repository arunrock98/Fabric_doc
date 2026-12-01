# Skill: data_quality
**Description:** Use to validate a table or a query result before it is trusted.

## Checks
- Row count vs previous load (±5 % default tolerance).
- Primary/business key uniqueness.
- Null rate on required columns.
- Reconciliation: one total vs the source system or silver layer.
- Freshness: max(load_ts) within SLA.

## Guardrails
- Read-only SQL. Report pass/fail per check with the query used.
