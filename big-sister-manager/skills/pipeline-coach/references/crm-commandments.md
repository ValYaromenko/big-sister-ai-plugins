# CRM Skills — Full Reference (MentorBook)

These 6 skills are the official Big Sister CRM evaluation criteria. Every deal is scored 1 (pass) or 0 (fail) on each skill. The aggregate score per skill across all deals determines the team's CRM health.

**Score thresholds:**
- Green: > 70%
- Yellow: 50–70%
- Red: < 50%

---

## 1. Notes

**What it checks:** Key outcomes from significant interactions — calls, meetings, or emails — are logged as notes on the deal.

**Pass:** A note exists for the relevant interaction, capturing: what was discussed, what was agreed, and what happens next.

**Fail:** A meaningful interaction occurred (call, meeting, email) but produced no note on the deal.

**Note format (recommended minimum):**
```
[Date] — [Call / Meeting / Email]
Summary: [What was discussed]
Outcome: [What was agreed or decided]
Next: [What happens next]
```

**Important:** Notes are evaluated per interaction, not by time elapsed. A deal with no recent interactions and no notes is not necessarily failing — if there have been no interactions, there is nothing to log. Only flag missing notes when there is evidence an interaction occurred without a corresponding note.

---

## 2. Brief

**What it checks:** After a discovery/briefing meeting, the customer's needs and situation are documented. This is not a specific tab or section — it can be fields on the deal, the organization record, or the contact record. The key is that the information is captured somewhere in the CRM.

**What must be documented:**
- Project scope / current situation (WHAT — from the WHAT-WHY-HOW framework)
- Business goals and impact (WHY)
- Technical or operational requirements
- Key challenges or decision criteria

**Pass:** These fields (wherever they are in the CRM) are populated after a briefing meeting has taken place.

**Fail:** A deal is at or past the Brief stage but none of the customer needs fields are populated.

**Connection to "Brief Before Offer":** If a deal is in the Offer stage but Brief fields are empty, this is a stage accuracy problem AND a process violation — an offer was made without completing discovery.

---

## 3. Offer

**What it checks:** When a deal has been quoted, the offer fields in the CRM are fully populated.

**Required fields:** Final price, offer number, creation date, current offer status.

**Pass:** All offer fields are complete.

**Fail:** A deal is in the Offer stage but pricing, offer number, or status is missing.

---

## 4. Stage

**What it checks:** The deal stage in the CRM accurately reflects where the deal actually is in the sales process.

**Stage sequence:** New → Qualify → Brief → Offer → Won / Lost

**A deal can only advance to the next stage when the current stage requirements are satisfied:**
- New → Qualify: Initial conversation logged, basic fit confirmed
- Qualify → Brief: Discovery meeting scheduled
- Brief → Offer: Brief fields populated (customer needs documented)
- Offer → Won/Lost: Formal decision from prospect

**Pass:** Stage matches actual deal activity.

**Fail (stage inflation):** Deal is in a later stage than its activity supports. Example: marked as "Offer" but Brief fields are empty and no discovery meeting is on record.

---

## 5. Next Step

**What it checks:** Every open deal has an active, scheduled next activity with a specific date and assigned owner.

**Pass:** An open task/activity exists on the deal with a future date and an owner assigned.

**Fail patterns:**
- Deal has no scheduled activity at all ("orphan deal")
- Last activity was completed but no new one was created
- Next step exists but is overdue (see No Overdue below)

**What does NOT count as a valid next step:**
- "Follow up soon" with no date
- An activity that has already passed with no replacement
- A note that mentions what should happen next, but no actual task created

---

## 6. No Overdue

**What it checks:** All tasks associated with a deal are completed on time. Zero overdue tasks.

**Pass:** No overdue tasks on the deal.

**Fail:** One or more tasks on the deal have a due date in the past and are not marked complete.

**Severity:**
- 1 overdue task: flag in next 1:1, understand the reason
- 2+ overdue tasks on one deal: HIGH risk — active conversation needed
- Pattern across multiple deals for one rep: process discipline issue, dedicated coaching priority

---

## Deal Risk Quick Reference

Highest-impact risk signals (priority order):

1. **Overdue tasks** — clearest process failure signal
2. **No Next Step** — deal is not being managed
3. **Stage inflation** — Brief stage with no Brief data, or Offer stage with no Offer data

Risk levels:
- **HIGH**: 2+ of the above signals on one deal
- **MEDIUM**: 1 of the above signals

---

## Insight Template (BS Format)

When surfacing pipeline risk to a manager, use this structure:

**Problem:** What is the data showing? (Specific, quantified)

**Reasons:** Which reps, which skills?
`Company problem → People metrics → People skills`

**Steps:** One concrete action per flagged rep.

Example:
> Problem: 4 of 9 open deals have no scheduled next step.
>
> Reasons: Watson — Overdue (2 deals), Stage accuracy. Dolores — Next Step missing on 3 deals.
>
> Steps:
> - Watson: Close overdue tasks on [Deal A] and [Deal B], then schedule next steps. Review stage on [Deal C] — it appears to be inflated.
> - Dolores: Schedule next steps on [Deal D], [Deal E], [Deal F] before end of day.
