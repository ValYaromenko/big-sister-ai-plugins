# Big Sister Manager — Coach's Playbook

**Version 0.1.0** | Revenue Governance for Sales Managers.

Objective, data-driven visibility into your team's performance — grounded in the Big Sister MentorBook methodology. No gut feel. No opinions. Just the stats.

---

## What This Plugin Does

The Big Sister Manager plugin gives sales managers a structured, methodology-driven way to answer three questions every week:

1. **How is my team actually performing?** — Team scorecard across CRM skills, Call skills, and Meeting skills
2. **What happened on that call or meeting?** — Objective skill scoring with evidence-backed coaching notes
3. **Which deals are at risk?** — Pipeline audit against the 6 CRM commandments

---

## Commands

| Command | What it does |
|---------|-------------|
| `/weekly-brief` | Monday morning summary: last week's metrics, pipeline health, top coaching priorities |
| `/rep-scorecard [rep name]` | Full individual scorecard with skills map, CRM hygiene score, and a ready-made 1:1 agenda |
| `/deal-risk` | Pipeline audit: flags at-risk deals by CRM skill violations, ranked by risk level and value |

---

## Skills

| Skill | Triggers when you ask about... |
|-------|-------------------------------|
| **Team Scorecard** | Team performance, weekly results, who needs coaching, skills map |
| **Call Review** | Reviewing a call or meeting, scoring a transcript, how a rep performed |
| **Pipeline Coach** | Pipeline health, CRM hygiene, overdue tasks, at-risk deals |

---

## The Methodology — MentorBook

This plugin runs on the **Big Sister MentorBook** — a data-driven sales methodology that scores performance across four channels: CRM, phone calls, meetings, and emails.

### CRM Skills (6 — scored 1/0 per deal)

| Skill | What It Checks |
|-------|---------------|
| Notes | Interaction outcomes logged on the deal |
| Brief | Customer needs documented (deal/org/contact fields) after discovery |
| Offer | Offer fields complete when at offer stage |
| Stage | Deal stage reflects actual status — not inflated |
| Next Step | Active, scheduled next activity exists |
| No Overdue | Zero overdue tasks on the deal |

### Call Skills (7 — scored 1/0/NA per qualification call)

Intro · Pause · Objections · Answers · Value · Next Step · Resume

Goal: confirm fit and book a Briefing Meeting.

### Meeting Skills (9 — scored 1/0/NA per briefing or offer meeting)

Ice Break · Right to Questions · Brief · BANT · Pause · Pitch · Objections · Closing · Next Step

Goal: deep discovery (WHAT-WHY-HOW) before any offer.

### Score Thresholds (all skills)
- Green: > 70%
- Yellow: 50–70%
- Red: < 50%

---

## Brand Identity

Big Sister colors and typography are defined in `brand/identity.md`. When generating visual reports or HTML scorecards, use the Big Sister color palette — Navy (`#0f1528`) headers, Green (`#27e28d`) for strong scores, Magenta (`#d643a9`) for red-zone alerts.

---

## Setup

Connect at least one of the following in Cowork settings:

- **CRM** (Pipedrive or Zoho) — required for pipeline audits and CRM scoring
- **Notetaker** (Fireflies) — required for call and meeting scoring

See `CONNECTORS.md` for the full list of supported tools.

---

## Feedback & Ideas

This is **v0.1.0** — the first release. New versions ship based on real usage.

Send feedback, bugs, and improvement ideas to: **claude-plugin@big-sister.ai**

See `CHANGELOG.md` for what's planned in upcoming versions.

---

## About Big Sister AI

This plugin is a free preview of Big Sister AI — a Revenue Governance Layer that gives sales teams an objective, standardized Sales Score across all interactions. The full platform automates all scoring continuously: every call, every meeting, every CRM entry, in real-time, delivered to your AI Inbox.

> *"You have the records. We turn them into a Sales Score."*

[big-sister.ai](https://big-sister.ai)

---

*Big Sister is the Referee, not the coach. Same standard, every rep, every call.*
