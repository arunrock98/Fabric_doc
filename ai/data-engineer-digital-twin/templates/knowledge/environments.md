# Environments

| Workspace | ID | Twin access | Purpose |
|---|---|---|---|
| FIN_DE_DEV  | <guid> | Contributor (may run jobs) | Development, tests |
| FIN_DE_PROD | <guid> | Viewer (read-only) | Production |

## Lakehouses
| Name | FIN_DE_DEV ID | FIN_DE_PROD ID |
|---|---|---|
| lh_fin_bronze | <guid> | <guid> |
| lh_fin_silver | <guid> | <guid> |
| lh_fin_gold   | <guid> | <guid> |

## Pipelines, schedules and SLAs
| Item | Schedule | Data ready by | Consumers | Owner |
|---|---|---|---|---|
| pl_fin_sap_fi_cdc | 04:30 daily | 05:15 | All finance pipelines | <name> |
| pl_fin_ap_daily | 05:30 daily | 07:00 | Controllers, Treasury payment run (Thursdays) | <name> |
| pl_fin_gl_close | Hourly 06:00–20:00 on WD1–WD3, else 05:45 daily | Hourly on close days | Group Controlling | <name> |

## Close calendar
WD1–WD3 of each month are close days. <link to the close calendar SharePoint list>

## Severity rules
- HIGH: SLA breached or at risk within 2 h; any failure of pl_fin_gl_close on a close day; Treasury payment-run day for AP.
- MEDIUM: failure with a retry window left; run time > 2x median on a critical pipeline.
- LOW: DEV failure, warning, or cosmetic issue.
