# Engineering standards

## Layers
- ES-01 bronze: raw, append-only, source column names, ingestion metadata (`_ingest_ts`, `_source_file`).
- ES-02 silver: cleaned, typed, deduplicated, conformed keys; one table per business entity.
- ES-03 gold: business-ready, modelled for consumption (facts/dims or aggregates); documented grain.

## Naming
- ES-04 Tables: `<layer>.<entity>` in snake_case (`silver.fi_ap_open_items`, `gold.ap_aging`).
- ES-05 Items: `pl_` pipelines, `nb_` notebooks, `df_` dataflows, `sm_` semantic models, `da_` data agents, `lh_` lakehouses.
- ES-06 Columns: snake_case; timestamps end `_ts`, dates `_date`, flags `is_`/`has_`.

## Jobs and pipelines
- ES-07 Every job is idempotent: a re-run gives the same result (MERGE or overwrite by partition, never blind append into silver/gold).
- ES-08 No `SELECT *` in silver or gold. List columns explicitly.
- ES-09 Every gold table has `load_ts` and a documented grain.
- ES-10 Parameterise dates and workspaces; no hard-coded paths to PROD in code.
- ES-11 Failures must raise, not be swallowed; log row counts in and out.

## Security
- ES-12 No secrets in code. Use connections / Key Vault references.
- ES-13 Vendor bank details (IBAN, account numbers) and personal data (one-time vendors, employee vendors) stay in restricted silver tables; gold and the data agent never see them.

## SAP FI conventions
- ES-18 Bronze keeps SAP field names (`bukrs`, `belnr`, `gjahr`, `buzei`, `wrbtr`, `dmbtr`); silver renames to business names (`company_code`, `document_no`, `fiscal_year`, `line_item`, `amount_doc_ccy`, `amount_lc`).
- ES-19 Business key for FI line items: company_code + fiscal_year + document_no + line_item.
- ES-20 Group reporting currency is EUR; convert with `silver.fx_rates_daily` at posting date unless the spec says otherwise.
- ES-21 Intercompany vendors are flagged `is_intercompany` in `silver.vendors`; exclude them from third-party AP metrics.

## SQL style
- ES-14 Inline subqueries with LEFT JOINs preferred over CTEs.
- ES-15 Upper-case keywords, one column per line, explicit aliases.

## Change and deployment
- ES-16 Develop in FIN_DE_DEV, commit to Git, promote via deployment pipeline. No direct edits in FIN_DE_PROD.
- ES-17 Schema changes to bronze sources require a note from the source owner in the PR.
