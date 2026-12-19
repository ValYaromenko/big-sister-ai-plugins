---
name: one-on-one-prep
description: Prepare a manager for a 1:1 with one seller from Big Sister data. Use when the user asks to prep a 1:1, "what should I talk about with <name>", or wants a seller's recent trend, strengths, gaps and calls to review together.
---

# 1:1 prep

Goal: one page the manager can open in the 1:1. Facts from Big Sister only; say "unknown" when a tool has no answer.

1. `bigsister_get_me`. If scope is `self`, the user can only prep for themselves: say so and continue with their own data.
2. Resolve the person with `bigsister_list_reps` (email or full name). Ask once if two people match.
3. `bigsister_get_rep_scores` for the last 30 and 90 days: Sales Score, trend, the two strongest and two weakest skills.
4. `bigsister_get_playbook` for the tip on each weak skill. Quote the company's own method, not general advice.
5. `bigsister_search_interactions` for the person, last 30 days. Pick two calls: one that went well, one that did not. For each, `bigsister_get_interaction` and `bigsister_get_transcript`, and quote the moment worth discussing with its timestamp.
6. If CRM is connected, `bigsister_get_crm_hygiene` and `bigsister_get_crm_conversion` with `rep`: deals without a next step, overdue follow-ups, conversion against the team.
7. Optional: `bigsister_get_practice` view=progress scope=team (authors) to see if they practised.

## Output

- Headline: one sentence on where they are and the direction.
- Wins to name (1-2, with call and moment).
- One skill to work on, with the method's tip and the call moment that shows it.
- CRM loose ends (if any).
- 3 questions to ask in the 1:1.
- Agreed next step placeholder: what, by when.

Tone: peer, specific, no lecture. Never rank the person against named colleagues.
