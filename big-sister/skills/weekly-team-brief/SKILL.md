---
name: weekly-team-brief
description: Write a manager's weekly team brief from Big Sister data. Use when the user asks for a weekly brief, team summary, "how did the team do this week", or a Monday update.
---

# Weekly team brief

1. `bigsister_get_me`: managers only for the team view; a seller gets a personal brief instead (same steps, own data).
2. `bigsister_get_team_scores` for the last 7 days and the 7 before: team Sales Score, change, skills that moved most.
3. `bigsister_search_interactions` last 7 days: volume by rep and channel, the best and the weakest call.
4. CRM, if connected: `bigsister_get_crm_hygiene` and `bigsister_get_crm_conversion` for the week.
5. `bigsister_get_inbox` for this week's report, to stay consistent with what the team already received.
6. `bigsister_get_crm_drafts` state=draft: drafts waiting for review, so nothing from calls is lost.

## Output (one screen)

- Headline number and direction.
- 3 things that moved (skill, rep or pipeline), each with the evidence.
- 1 call to share with the team and why.
- Risks: deals without next steps, overdue follow-ups, drafts waiting.
- Next week's one focus skill, from the Playbook.

Name people only for wins or for their own action items. No leaderboard.
