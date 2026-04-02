---
description: Flag at-risk deals across the pipeline
allowed-tools: Read
argument-hint: [optional: rep name, deal name, or "all"]
---

Audit the pipeline for at-risk deals using the Big Sister CRM commandments and deal health signals.

## What to do

1. Pull all open deals from ~~CRM (Pipedrive / Zoho). If $ARGUMENTS specifies a rep or deal name, filter accordingly. Otherwise review the full pipeline.

2. For each deal, check all 6 CRM commandments and stall indicators.

3. If call data is available from ~~notetaker (Fireflies), cross-reference call quality scores for deals in Brief or Offer stage.

## Risk Assessment — What to Check

For each open deal, evaluate:

**CRM Commandment Violations (flag any of these):**
- Any overdue task (No Overdue violation)
- No active next step scheduled (Next Step violation)
- Stage appears inflated vs. actual deal activity

**Stall Signals:**
- Deal has been in the same stage for: New/Qualify >14 days, Brief >21 days, Offer >30 days
- Last note was marked "waiting to hear back" with no follow-up scheduled
- Only one contact on the deal (single-threaded)
- Multiple overdue tasks (2+)

**Call Quality Signals (if Fireflies data available):**
- Last meeting scored below 3/5 on Discovery Quality for deals in Brief stage
- Last call ended with no confirmed next step (Next Step Clarity score 1-2)
- Objection Handling score below 3 for deals in negotiation

## Output Format

### Risk Summary
```
Deals reviewed: [N]
At-risk deals identified: [N] ([X%] of pipeline)
Total at-risk value: [$X]

Risk breakdown:
  HIGH risk: [N] deals ([$X] value)
  MEDIUM risk: [N] deals ([$X] value)
```

### At-Risk Deal List

For each flagged deal, ordered by risk level then value:

```
[DEAL NAME] — [REP] — [$VALUE] — [STAGE]
Risk level: HIGH / MEDIUM
Days in current stage: [N]

Violations:
  - [Commandment / Signal]: [Specific gap]
  - [Commandment / Signal]: [Specific gap]

Recommended action: [Specific, immediate next step for manager]
```

### Per-Rep Risk Summary

Quick table: Rep | Open Deals | At-Risk | % At-Risk | Total At-Risk Value

Flag any rep where more than 40% of their open deals are at-risk. This is a process discipline issue, not just an individual deal problem.

### Immediate Actions (Top 5)

Ranked by deal value × risk level. These are the deals that need manager attention today:

1. [Deal] — [Rep] — [Why urgent] — [Exact action to take]
2. ...

## Framing

Frame every flagged deal as a specific, solvable problem — not a lost cause. The goal is to give the manager a clear action list that protects pipeline, not a post-mortem.

For each at-risk deal, there are only three outcomes:
1. Re-engage with a specific strategy (and document it in CRM)
2. De-risk by adding a second contact or escalating
3. Mark as Lost and remove from pipeline (pipeline inflation is worse than a smaller pipeline)

Recommend the appropriate path for each deal based on the signals observed.
