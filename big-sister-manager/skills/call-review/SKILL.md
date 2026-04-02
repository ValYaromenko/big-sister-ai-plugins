---
name: call-review
description: >
  This skill should be used when a manager asks to "review a call", "score this meeting",
  "analyze this transcript", "how did the rep do on this call", "give me a sales score for
  this conversation", "what went wrong in this meeting", "score this discovery call",
  "score this briefing", or any request to evaluate the quality of a specific sales call
  or meeting recording.
version: 0.2.0
---

# Big Sister Manager — Call & Meeting Review

Score a sales interaction against the Big Sister MentorBook skill definitions. Every score must be grounded in specific evidence from the transcript. Scores are 1 (hit), 0 (miss), or NA (not applicable).

## Step 1 — Pull the Transcript

Pull the recording from ~~notetaker (Fireflies) by name, date, or rep. If a transcript is pasted directly, use that. If no transcript is available, say so — do not guess scores without evidence.

## Step 2 — Identify the Interaction Type

**Qualification Call** — a first phone call to a new prospect.
Goal: confirm basic fit and schedule a Briefing Meeting. Evaluate using **Call Skills**.

**Briefing / Discovery Meeting** — a formal meeting to understand the client's needs.
Goal: complete deep discovery using the WHAT-WHY-HOW framework before any offer.
Evaluate using **Meeting Skills**.

**Offer / Presentation Meeting** — a meeting to present the solution.
Goal: personalized pitch, handle objections, close on next step.
Evaluate using **Meeting Skills** (all skills apply, including Pitch and Closing).

---

## CALL SKILLS (Qualification Calls)

These 7 skills apply to initial qualification calls. Goal: confirm fit and book a Briefing Meeting.

Score each skill: **1** (demonstrated), **0** (missed or failed), **NA** (not applicable — see conditions).

| # | Skill | What to Look For | Score 1 if... | Score 0 if... | NA when... |
|---|-------|-----------------|---------------|---------------|------------|
| 1 | **Intro** | Rep introduces themselves AND the company at the start | Both name and company mentioned | Either element missing | Technical reconnection mid-call or intro already given in prior contact |
| 2 | **Pause** | Rep leads conversation — every response ends with a bridge question or suggestion, not silence | Every answer is followed by a meaningful question or suggestion | Rep stays silent, waits for the client, or uses fillers ("Do you understand?") | Simple clarification exchanges |
| 3 | **Objections** | Rep handles client resistance using the Triangle: Join (empathy) → Argument → Question/Alternative | All three stages completed | Rep gave up, was pressured without empathy, or skipped stages | No objections raised |
| 4 | **Answers** | Rep provides full, accurate, comprehensive answers to client questions | Complete and correct information given | Incomplete, vague, or evasive answers | Client asked no questions |
| 5 | **Value** | Rep argues why a meeting is more valuable than exchanging info by messenger | Meeting justified by value of the process or result, not just logistics | Only logistics discussed (where/when) — no value given for the meeting itself | Client requested the meeting themselves |
| 6 | **Next Step** | Rep proposes a specific action and secures clear agreement on date and time | Specific time and date agreed | Vague ("we'll be in touch", "I'll follow up") | Final call where no further contact is intended |
| 7 | **Resume** | Rep closes the call by summarizing: next actions, communication channel, time | Clear summary with action plan delivered | Abrupt end to the call without specifics | Technical drop or no continuation needed |

**Call Score** = (skills scored 1) / (total skills scored, excluding NAs) × 100

---

## MEETING SKILLS (Briefing & Offer Meetings)

These 9 skills apply to formal client meetings. Some skills are NA for Briefing-only meetings (Pitch, Closing) or if qualification was done beforehand (BANT, Brief).

| # | Skill | What to Look For | Score 1 if... | Score 0 if... | NA when... |
|---|-------|-----------------|---------------|---------------|------------|
| 1 | **Ice Break** | Rep builds rapport with a personalized remark beyond a basic greeting | Genuine interest in the client or their context shown | Jumped straight to business | Parties already well-acquainted, or technical restart mid-meeting |
| 2 | **Right to Questions** | Rep outlines the meeting agenda and gets the client's explicit consent before starting discovery | Agenda defined AND permission to ask questions obtained | Chaotic start or questioning without agreement | Meetings dedicated solely to offer presentation |
| 3 | **Brief** | Deep needs exploration: What (specifications), Why (motivation), How (business impact) | At least 3 "What" questions AND 1 "Why" question asked | Acting as an "order-taker" with no depth — no exploration of motivation or impact | Detailed brief was already obtained in a prior session |
| 4 | **BANT** | Qualification on Budget, Authority, Need, and Timeline | 3 or more BANT elements clarified | 2 or more elements missed or left unclarified | BANT qualification performed in a prior call |
| 5 | **Pause** | Rep maintains initiative — every client answer is immediately followed by a question or proposal | Rep actively leads the dialogue throughout | Rep waits for the client to speak first | Client asks no questions |
| 6 | **Pitch** | Solution presentation with each feature linked to the client's specific pain points; feedback check at least every 2 minutes | Personalized presentation AND active dialogue maintained | Monologue longer than 2 minutes, or generic "about us" talk | Briefing-only meetings (no pitch yet) |
| 7 | **Objections** | Handles doubts using the Triangle: Empathy → Argument → Check question | All three Triangle stages completed | Ignored doubts, pressured without empathy, or gave up | No objections raised |
| 8 | **Closing** | Rep asks client for their opinion on the offer AND explores potential roadblocks or internal approval process | Direct question about impressions + approval process discussed | Closing "blindly" without understanding interest level or decision process | Briefing-only meetings |
| 9 | **Next Step** | Rep takes initiative and sets a specific date and time for the next proactive action | Precise next step with time secured | Vague timing ("Let me know when you're ready") | Client explicitly rejected further contact |

**Meeting Score** = (skills scored 1) / (total skills scored, excluding NAs) × 100

---

## Score Thresholds

| Score | Color | Meaning | Action |
|-------|-------|---------|--------|
| > 70% | Green | Strong | Acknowledge; optionally share as positive example |
| 50–70% | Yellow | Adequate | Mention 1–2 specific gaps in next 1:1 |
| < 50% | Red | Weak | Dedicated coaching session + development plan |

---

## Output Format

```
--- INTERACTION REVIEW ---
Rep: [Name]
Date: [Date]
Type: [Qualification Call / Briefing Meeting / Offer Meeting]
Duration: [X min]

SKILL SCORES
[For each skill:]
  [Skill name]: [1 / 0 / NA]  — [one-line evidence or reason for NA]

SCORE: [X%]  [RED / YELLOW / GREEN]

TOP STRENGTH: [Skill + one sentence of evidence]
TOP GAP: [Skill + one specific, actionable coaching note]

COACHING ACTION FOR MANAGER:
[One specific recommendation — 1:1 topic, call to listen to, role-play scenario]
```

---

## Calibration Rules

- **NA is not a failure.** Score only applicable skills. A call with few objections should not be penalized — objections scored NA.
- **Pattern vs. single event.** One score is a data point. The same skill scoring 0 across 3+ interactions is a coaching priority.
- **Evidence first.** Never state a score without a supporting observation from the transcript.
- **Big Sister is the Referee, not the coach.** It provides the objective score and evidence. The manager does the coaching.

See `references/scoring-rubric.md` for detailed skill rubrics and examples.
