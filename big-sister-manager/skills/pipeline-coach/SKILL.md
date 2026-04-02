---
name: pipeline-coach
description: >
  This skill should be used when a manager asks about "pipeline health", "deal risks",
  "what deals are at risk", "CRM hygiene", "overdue tasks", "which deals are stalling",
  "pipeline review", "missing next steps", "are the deals clean in CRM",
  "audit the pipeline", or any request to assess deal quality or CRM compliance.
version: 0.2.0
---

# Big Sister Manager — Pipeline Coach

Audit pipeline health against the Big Sister CRM skills. Every flag must be grounded in specific data from the CRM. No guessing — only what the CRM actually shows.

## Core Principle

**"If It's Not in CRM, It Doesn't Exist."**

A deal without a next step or with overdue tasks is not being managed — it's guesswork. The goal of a pipeline review is not to count deals. It's to confirm that each deal is actively and correctly tracked.

## The 6 CRM Skills (from the MentorBook)

These are the only criteria to evaluate. Score each deal on each skill as 1 (pass) or 0 (fail).

| Skill | Pass Condition |
|-------|---------------|
| **Notes** | Key outcomes from calls, meetings, or emails are logged as notes on the deal |
| **Brief** | After a discovery meeting, the customer's needs are documented — this can be fields on the deal, organization, or contact record (project scope, business goals, key challenges, technical needs) |
| **Offer** | When a deal has reached the offer stage, the offer fields are complete: final price, offer number, creation date, status |
| **Stage** | The deal stage reflects the deal's actual position in the sales process — it hasn't been inflated to look good on the pipeline |
| **Next Step** | The deal has an active, scheduled next activity with a specific date and owner |
| **No Overdue** | There are zero overdue tasks on the deal |

**Score thresholds (per skill, across all deals):**
- Green: > 70% of deals pass this skill
- Yellow: 50–70% pass
- Red: < 50% pass

## What to Pull from the CRM

Pull all open deals from ~~CRM. For each deal, check the 6 skills above.

Focus the deal risk analysis on two highest-impact signals:

**1. Overdue tasks** — A deal with one or more overdue tasks is actively at risk. This is the clearest process failure signal.

**2. No Next Step** — A deal with no scheduled next activity is an orphan. It is not being managed. Depending on the deal stage, this is either a coaching opportunity or a sign the deal should be marked Lost.

**3. Stage accuracy** — Check whether a deal's stage matches its actual activity history. A deal in "Offer" with no record of a discovery meeting or brief fields populated is likely inflated.

The remaining skills (Notes, Brief, Offer) contribute to the overall CRM score but are secondary to the two above for immediate risk triage.

## Deal Risk Levels

**HIGH risk:** 2 or more of the following:
- Has overdue task(s)
- Has no scheduled next step
- Stage appears inflated (e.g., Offer stage with no Brief data)

**MEDIUM risk:** 1 of the following:
- Has overdue task(s)
- Has no scheduled next step

## Pipeline Audit Output

### 1. CRM Score Summary

```
Open deals reviewed: [N]
Total pipeline value: [$X]

CRM SKILL SCORES
  Notes:      [X%]  [RED / YELLOW / GREEN]
  Brief:      [X%]  [RED / YELLOW / GREEN]
  Offer:      [X%]  [RED / YELLOW / GREEN]
  Stage:      [X%]  [RED / YELLOW / GREEN]
  Next Step:  [X%]  [RED / YELLOW / GREEN]
  No Overdue: [X%]  [RED / YELLOW / GREEN]

At-risk deals: [N HIGH] / [N MEDIUM]
```

### 2. At-Risk Deals

For each HIGH and MEDIUM risk deal:

```
[DEAL NAME] | [REP] | [$VALUE] | [STAGE]
Risk: HIGH / MEDIUM

Issues:
  - [Skill]: [Specific problem]
  - [Skill]: [Specific problem]

Recommended action: [One specific thing the manager should do]
```

### 3. Per-Rep Summary

Table: Rep | Open Deals | Overdue | No Next Step | CRM Score %

Flag any rep with more than 2 overdue deals or more than 40% of deals missing a next step.

### 4. Insight (BS Format)

After the audit, produce a brief manager insight using this structure:

**Problem:** What metric or pattern is at risk? (e.g., "3 of your 8 open deals have no next step scheduled")

**Reasons:** Which reps and which skills are contributing? (e.g., "Watson: Overdue, Stage. Dolores: Notes, Next Step")

**Steps:** One specific action per flagged rep (e.g., "Watson — review and close overdue tasks on [Deal], then schedule a next step. Dolores — update Notes on [Deal] and [Deal] from last week's calls")

## Connecting Pipeline Risk to L2M / M2W

If L2M or M2W metrics are available, connect the dots:

- **Low CRM score + low L2M** → likely issue with Call skills and/or missing next steps on early-stage deals
- **Low CRM score + low M2W** → likely issue with Meeting skills and/or missing Brief fields (customer needs not documented before the offer)

This connection is the core of the Big Sister methodology: company results → people metrics → people skills. Always trace the pipeline problem back to the specific skill causing it.

## What Not to Flag

- Do not flag deals for having no notes logged in the past N days — note frequency is not a commandment. What matters is whether notes exist for the interactions that happened.
- Do not create rules that aren't in the 6 CRM skills above.
- Do not mark a deal as Lost or suggest closing it — that's the manager's call. Surface the risk and recommend a conversation.

See `references/crm-commandments.md` for full skill definitions and examples.
