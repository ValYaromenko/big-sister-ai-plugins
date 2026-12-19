---
name: warm-base-check-in
description: Find who in the warm base to get back in touch with and why, from recent calls and CRM, and draft short check-in messages. Use when the user asks who to reach out to, "who have we not talked to in a while", re-engagement, or keeping relationships warm.
---

# Warm base check-in

1. `bigsister_search_interactions` for the last 90-180 days: customers and contacts with calls, the last call date per customer.
2. `bigsister_get_crm_conversion` and `bigsister_get_crm_hygiene`: won customers, lost deals worth revisiting, open deals that went quiet.
3. For each candidate, read the last call (`bigsister_get_interaction`) for a reason to write: something they said they would do, a timing they named, an open question.
4. If the user has email or calendar connectors, check the last contact there too; otherwise say the list is from calls and CRM only.

## Output

- A list of up to 10 people: who, last touch, the reason to write now (from their own words or a dated event), the suggested channel.
- A 2-3 sentence draft for each, personal, no pitch, one light ask.

Respect rules the company wrote in the Brain (for example people not to contact). Drafts only; nothing is sent.
