---
name: follow-up-draft
description: Draft a customer follow-up email after a sales call, grounded in the transcript and the company's method. Use when the user asks to write a follow-up, recap email, "send them a summary", or next-step email after a call.
---

# Follow-up draft

1. Find the call (`bigsister_search_interactions`, then `bigsister_get_interaction`).
2. `bigsister_get_transcript`: what the customer said they need, their words, the agreed next step, who else is involved, dates.
3. `bigsister_get_crm_drafts` with `interaction_id`: reuse the deal note Big Sister already drafted so CRM and email agree.
4. `bigsister_get_brain` (if allowed): Product, Pricing and Rules blocks, so the email promises only what the company sells and follows its rules.

## Draft rules

- In the customer's language (the language of the call).
- Under 150 words. Subject names the next step.
- Their problem in their words, what we agreed, the one next step with a date, one clear ask.
- No invented prices, features or dates. If the call left something open, write it as a question.
- Show the draft to the user. Never send it: the user sends from their own mail.
