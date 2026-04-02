---
description: Deep-dive scorecard for a specific rep
allowed-tools: Read
argument-hint: "rep name, optional: time period e.g. last 30 days"
---

Generate a full individual rep scorecard for $ARGUMENTS using the Big Sister 7-dimension methodology.

## What to do

1. Identify the rep from $ARGUMENTS. If no rep is specified, ask the manager which rep to review.

2. Pull all available data for this rep for the requested period (default: last 30 days):
   - All calls and meetings from ~~notetaker (Fireflies)
   - All open and recently closed deals from ~~CRM (Pipedrive / Zoho)
   - Email activity from ~~email (Gmail) if available

3. Score the rep across all dimensions using the Big Sister methodology.

## Scorecard Structure

### Rep Overview
```
Rep: [Name]
Period: [Date range]
Calls reviewed: [N] | Meetings reviewed: [N]
Open deals: [N] | Won this period: [N] | Lost this period: [N]
```

### 7-Dimension Skills Map

For each of the 7 dimensions, provide:
- Dimension score (1-5) averaged across all reviewed calls
- Evidence: the most representative quote or behavior observed
- Trend: improving / stable / declining (if prior data available)
- Coaching note: one specific, actionable improvement

Dimensions:
1. Discovery Quality
2. Objection Handling
3. Talk Ratio
4. Next Step Clarity
5. Rapport & Pacing
6. Product Knowledge
7. Closing Signals

Show as a table with color coding:
- Green (4-5): Strong
- Yellow (3): Monitor
- Red (1-2): Coaching priority

### CRM Hygiene Score

Check all open deals for compliance with the 6 commandments. Show:
- Notes compliance: X% of deals have a note in last 7 days
- Brief compliance: X% of qualifying+ deals have Brief complete
- Offer compliance: X% of offer-stage deals have Offer complete
- Stage accuracy: any deals flagged as potentially overstated
- Next Step compliance: X% of deals have an active next step
- No Overdue: X% of deals have zero overdue tasks

### Composite Sales Score
```
Skills Score:   [X/35 → normalized to 0-100]
CRM Score:      [X/6 commandments → normalized to 0-100]
Overall:        [Average of both scores]
```

### Strengths
Call out 1-2 specific strengths with evidence. Be precise — not "good communicator" but "consistently ends calls with a specific, calendared next step (4 out of 5 reviewed calls)."

### Development Priorities (Max 3)
Rank by revenue impact. For each:
```
Priority: [Dimension or commandment]
Pattern: [What specifically was observed, and how often]
Impact: [Why this matters for deal outcomes]
Coaching action: [What the manager should do — specific]
```

### Suggested 1:1 Agenda
Based on the scorecard findings, suggest a 2-3 item 1:1 agenda:
- What to celebrate (specific win)
- What to work on (top gap with a suggested coaching question — not a lecture)
- What to track (one metric to monitor next week)

## Important Notes

- Ground every score in observed evidence. If data is limited, note the limitation.
- A single call score is a data point. A pattern across 3+ calls is a development priority.
- Frame coaching priorities as opportunities, not failures. The goal is to help the rep improve, not to build a case against them.
- All individual performance data is confidential. Do not include this scorecard in team-wide communications.
