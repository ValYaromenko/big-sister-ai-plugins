# Changelog — Big Sister Manager Plugin

## v0.1.0 — April 2026 (First Release)

First public release. Covers the core manager use case: team performance visibility.

### What's included
- **Team Scorecard skill** — weekly and monthly team overview using CRM + call data
- **Call Review skill** — score qualification calls (7 Call Skills) and meetings (9 Meeting Skills) using MentorBook rubric
- **Pipeline Coach skill** — audit pipeline against the 6 CRM skills, flag overdue and orphan deals
- **`/weekly-brief` command** — Monday morning brief with last week's metrics and coaching priorities
- **`/rep-scorecard` command** — full individual scorecard with 1:1 agenda
- **`/deal-risk` command** — pipeline audit ranked by risk level and deal value
- **Brand identity** — Big Sister color palette and typography for visual outputs

### Known limitations in v0.1.0
- Email skill scoring not yet included (planned for v0.2.0)
- Automated weekly delivery not yet supported (manual trigger only)
- Rep comparison benchmarking not yet included
- No integration with Big Sister's native Sales Score API (manual scoring only)

---

## Planned — v0.2.0

- Email skill scoring (personalization, clarity, next step in written communications)
- Automated weekly brief via scheduled delivery
- Rep benchmarking against team average
- Positive insight format (celebrating wins proactively, not just flagging gaps)
- Connect to Big Sister API for native Sales Score data

## Planned — v0.3.0

- SalesBook integration (scripts and playbooks per deal stage)
- L2M / M2W trend analysis with root-cause skill tracing
- Manager-level monthly report in Big Sister insight format

---

## Feedback & Ideas

Send feedback, bugs, and improvement requests to: **claude-plugin@big-sister.ai**

Ideas that will be considered for future versions:
- New skill categories you want scored
- CRM fields or signals you want tracked
- Report formats that would be more useful
- Connectors you want supported beyond Pipedrive/Zoho/Fireflies

Every version improves based on real usage. Thank you for using the plugin.
