---
name: sales-report
description: Build a sales performance report as a shareable artifact (page or deck) from Big Sister data for a chosen period. Use when the user asks for a sales report, monthly or quarterly review, board or leadership update on sales, or a report to share with the team.
---

# Sales report

1. Ask only if missing: period and audience (team, leadership, board). Default: last full month, leadership.
2. `bigsister_get_monthly_report` for the month (managers), or `bigsister_get_team_scores` for a custom window and the window before.
3. `bigsister_search_interactions`: call volume by channel and rep, best calls.
4. `bigsister_get_crm_conversion` and `bigsister_get_crm_hygiene` if connected.
5. `bigsister_get_playbook` for skill names and the score scale.

## Build

- An artifact (page or slides), not a wall of text.
- Sections: headline and 3 numbers; Sales Score trend; skills that moved; pipeline and conversion; 2 calls worth hearing; risks; next period's focus.
- Charts: one idea per chart, period over period.
- Every number carries its period and source (Big Sister, CRM). Unknown stays unknown.
- For a leadership or board audience, show the team, not individual rankings.
