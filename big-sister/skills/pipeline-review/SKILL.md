---
name: pipeline-review
description: Review pipeline health and CRM discipline from Big Sister's CRM data and calls. Use when the user asks about pipeline, CRM hygiene, stuck deals, conversion, "which deals need attention", or forecast risk.
---

# Pipeline review

1. `bigsister_get_crm_hygiene` (last 30 days, optional `rep`): open deals, deals with no next action, overdue follow-ups and next steps.
2. `bigsister_get_crm_conversion`: won, lost, conversion by stage and revenue.
3. `bigsister_get_brain` (managers): the company's pipeline stages and rules, to judge against their own process.
4. For deals at risk, `bigsister_search_interactions` by customer to see the last call and what was agreed.
5. `bigsister_get_crm_drafts` for notes and next steps drafted from calls but not yet written to the CRM.

If CRM is not connected, say so and stop after offering to review calls instead.

## Output

- Health in 3 numbers: open deals, % with a next step, overdue follow-ups.
- Top 5 deals to act on: deal, why (no next step, stale, lost momentum on the last call), the action, the owner.
- Conversion: where deals drop, against the company's own stages.
- Drafts waiting: count and the 3 oldest.

Big Sister reads the CRM; changes are made in the CRM or confirmed in the Big Sister app.
