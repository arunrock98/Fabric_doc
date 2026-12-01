# Environments

| Workspace | ID | Twin access | Purpose |
|---|---|---|---|
| DE_DEV  | <guid> | Contributor (may run jobs) | Development, tests |
| DE_PROD | <guid> | Viewer (read-only) | Production |

## Lakehouses
| Name | DE_DEV ID | DE_PROD ID |
|---|---|---|
| lh_bronze | <guid> | <guid> |
| lh_silver | <guid> | <guid> |
| lh_gold   | <guid> | <guid> |

## Pipelines, schedules and SLAs
| Item | Schedule | SLA (data ready by) | Consumers | Owner |
|---|---|---|---|---|
| pl_retail_daily_load | 06:00 daily | 07:00 | Leadership revenue dashboard | <name> |
| <item> | <cron> | <time> | <report/team> | <name> |

## Severity rules
- HIGH: SLA breached or at risk within 2 h, or a leadership / finance-close consumer is affected.
- MEDIUM: failure with a retry window left, or a non-critical consumer.
- LOW: dev failure, warning, or cosmetic issue.
