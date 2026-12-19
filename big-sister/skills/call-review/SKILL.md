---
name: call-review
description: Review one sales call or meeting skill by skill from Big Sister scores and the transcript. Use when the user asks to review a call, "how did this call go", "what should I have done differently", or names a call, customer or date.
---

# Call review

1. Find the call: if the user gave an id, use it; otherwise `bigsister_search_interactions` by customer, rep or date and confirm which one if several match.
2. `bigsister_get_interaction` for each skill's score (1-5) and the scorer's reason.
3. `bigsister_get_transcript` for the moments. Page with `from_s` for long calls.
4. `bigsister_get_playbook` for the company's skill definitions and tips.
5. `bigsister_list_score_reviews` with the interaction id: if a score was reviewed by the Referee, use the final score and mention it.

## Output

- One line: type of call, outcome, Sales Score of the call.
- What worked: up to 3 skills with a quoted moment each (timestamp).
- What to change: the 2 changes that would have raised the score most, each with the moment, what was said, and a better line in the company's method.
- Next step for the deal if the call shows one.

Ground every claim in a quote or a score. If the call is not scored yet, say so and review from the transcript only, marked as unscored.
