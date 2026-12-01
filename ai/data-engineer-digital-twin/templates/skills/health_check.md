# Skill: health_check
**Description:** Use for the daily status of Fabric jobs plus today's meetings, emails and chats.

## Steps
1. For each item in environments.md, get job instances for the last 24 h (job-status tool).
2. List failures, long runs (> 2× median) and missed schedules; assign severity using environments.md rules.
3. For gold tables, report last refresh time and row count change vs the previous run (da_fin_twin).
4. Today's calendar events, unread emails needing action, Teams mentions.
5. Output sorted HIGH → MEDIUM → LOW, then calendar, then inbox. Max 15 lines.

## Guardrails
- Read-only. Do not re-run anything.
