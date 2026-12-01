# Runbooks — known failure patterns

## RB-01 SAP extract schema drift (field renamed / missing)
Signal: `AnalysisException ... cannot resolve column` in a silver notebook after an extract deployment.
Do: compare bronze schema vs the previous day; confirm with the SAP extract owner; map the new name in the silver notebook in FIN_DE_DEV; re-run in DEV; reconcile open-item count and EUR total vs yesterday (±2 %); promote via deployment pipeline.
Don't: edit PROD notebooks directly; ask for an SAP rollback without the owner.

## RB-02 CDC backlog after SAP maintenance
Signal: pl_fin_sap_fi_cdc runs > 2x median, low row counts on Monday after a patch weekend.
Do: check the CDC lag in the source monitor; let the catch-up finish before downstream runs; delay pl_fin_ap_daily and inform Controlling if the 07:00 SLA is at risk.
Don't: run downstream pipelines on a partial extract.

## RB-03 Capacity throttling on close days
Signal: `CapacityLimitExceeded`, queued jobs, Spark HTTP 430 on WD1–WD3.
Do: check the Capacity Metrics app; pause non-finance background jobs per the close agreement; re-run.
Don't: scale capacity without approval.

## RB-04 Expired source connection
Signal: 401/403 on the SAP or file connection.
Do: identify the connection owner; renew; re-run.
Don't: paste credentials into notebooks.

## RB-05 Missing FX rates
Signal: null `amount_eur` for new postings; rows dropped by a NOT NULL check.
Do: check `silver.fx_rates_daily` for the posting date; re-load rates; re-run the AP and GL loads.
Don't: fill rates manually in gold.

## RB-06 Duplicate FI line items after MERGE
Signal: MERGE fails with multiple source rows matching.
Do: deduplicate on company_code + fiscal_year + document_no + line_item, latest `_ingest_ts`.
