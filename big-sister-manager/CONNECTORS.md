# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool you connect in that category. The Big Sister Manager plugin is tool-agnostic — it works with any CRM, notetaker, or email system that has a Cowork connector.

## Connectors for this plugin

| Category | Placeholder | Recommended | Other Options |
|----------|-------------|-------------|---------------|
| CRM | `~~CRM` | Pipedrive, Zoho CRM | HubSpot, Salesforce |
| Notetaker / Call Recording | `~~notetaker` | Fireflies | Gong, Fathom, tl;dv |
| Email | `~~email` | Gmail | Outlook |
| Calendar | `~~calendar` | Google Calendar | Outlook Calendar |

## What each connector unlocks

**CRM connector** — required for pipeline audits and CRM hygiene scoring. Enables: deal data, stages, tasks, notes, contacts, overdue detection.

**Notetaker connector** — required for call scoring and team scorecards. Enables: transcript analysis, talk ratio, skill dimension scoring, meeting review.

**Email connector** — enhances team scorecards and rep scorecards. Enables: email activity tracking, follow-up pattern analysis.

**Calendar connector** — optional enhancement. Enables: activity cadence context and meeting frequency tracking.

## Minimum setup

The plugin works with CRM only (pipeline audit and CRM hygiene). To unlock call scoring and team scorecards, connect a notetaker.
