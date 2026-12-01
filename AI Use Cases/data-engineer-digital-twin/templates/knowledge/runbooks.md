# Runbooks — known failure patterns

## RB-01 Schema drift (column renamed / missing)
Signal: `AnalysisException ... cannot resolve column` / column not found.
Do: compare the source schema vs yesterday; confirm with the source owner; map the new name in the silver notebook in DE_DEV; re-run in DEV; validate row counts ±5 %; promote.
Don't: edit PROD notebooks directly; rename source columns back without the owner.

## RB-02 Capacity throttling
Signal: `CapacityLimitExceeded`, long queues, HTTP 430.
Do: check Capacity Metrics app; re-run off-peak; check for runaway notebooks.
Don't: scale capacity without approval.

## RB-03 Expired credential / connection
Signal: 401/403 on a source connection.
Do: identify the connection owner; renew; re-run.
Don't: paste credentials into notebooks.

## RB-04 Late or missing source file
Signal: 0 rows read, file-not-found.
Do: check the landing folder and the source system; inform consumers if the SLA is at risk.
Don't: load yesterday's file again as today's.

## RB-05 Duplicate keys after MERGE
Signal: MERGE fails with multiple source rows matching.
Do: deduplicate the source on business key + latest `_ingest_ts`.
