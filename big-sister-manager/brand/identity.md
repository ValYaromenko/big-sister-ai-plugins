# Big Sister AI — Brand Identity

Apply this identity when generating visual outputs, formatted reports, HTML artifacts, or any content that carries the Big Sister brand.

---

## Colors

### Primary
| Name | Hex | Use |
|------|-----|-----|
| Black | `#000000` | Primary text, backgrounds, logo on light |
| White | `#ffffff` | Text on dark, logo on dark, clean surfaces |

### Accent Palette
| Name | Hex | Primary Use |
|------|-----|------------|
| Lime | `#c4ed83` | Highlights, positive signals, Green scores |
| Green | `#27e28d` | Success states, "hit" scores, Green zone |
| Cyan | `#2fc3ea` | Secondary accent, data visualization |
| Blue | `#236ee5` | Primary brand accent, CTAs, links |
| Indigo | `#2825b7` | Deep accent, headers |
| Navy | `#0f1528` | Dark backgrounds, strong contrast surfaces |
| Purple | `#431984` | Secondary dark accent |
| Magenta | `#d643a9` | Alerts, attention |
| Ice | `#f8fcff` | Light backgrounds, card surfaces |

### Gradients
| Name | From | To | Use |
|------|------|----|-----|
| Lime to Green | `#c4ed83` | `#27e28d` | Positive / Green zone |
| Cyan to Blue | `#2fc3ea` | `#236ee5` | Primary brand gradient |
| Pink to Purple | `#d643a9` | `#431984` | Alerts, Red zone |
| Indigo to Navy | `#2825b7` | `#0f1528` | Dark surfaces, headers |

### Score Color Mapping (Big Sister standard)
| Score | Color | Hex |
|-------|-------|-----|
| Green (> 70%) | Lime / Green | `#c4ed83` / `#27e28d` |
| Yellow (50–70%) | Warning amber | `#f5a623` |
| Red (< 50%) | Magenta / Pink | `#d643a9` |

---

## Typography

### Headings: RockStar Medium
- Use for H1, H2, H3, H4
- Tracking: H1 = -10% | H2/H3 = -5% | H4 = 0%
- Never all-caps or all-lowercase
- Source: https://rentafont.com/fonts/rock-star

### Body: Proba Pro Regular
- Use for body copy, labels, captions, UI text, table content
- Never all-caps or all-lowercase
- Source: https://www.myfonts.com/collections/proba-pro-font-mint-type

### Fallback (web/HTML)
When custom fonts aren't available, use:
- Headings: `'Inter', 'Helvetica Neue', Arial, sans-serif` — semibold/bold weight
- Body: `'Inter', 'Helvetica Neue', Arial, sans-serif` — regular weight

---

## Voice & Tone

- **Clinical and objective.** Big Sister is a Referee, not a coach. Tone is precise, confident, slightly sharp.
- **No hype.** No corporate softness. No "amazing" or "incredible."
- **Data first.** Every claim backed by a metric or observed behavior.
- **Actionable.** Every insight has a next step.
- **Encouraging — but specific.** "Marcus's Talk Ratio improved from 58% to 44%" — not "great job, Marcus."

### Never say:
- "Sales coach" or "coaching platform" — Big Sister is a **Revenue Governance Layer**
- "Amazing", "incredible", "game-changer"
- Vague praise without data

### Use instead:
- "Revenue Governance Layer"
- "Sales Score"
- "Objective scoring and governance"
- "The Referee" (when comparing to Gong/Clari: "Gong records. We score.")

---

## HTML Report Template (when generating visual scorecards or dashboards)

When generating an HTML artifact for a team scorecard, rep scorecard, or pipeline audit, use this CSS foundation:

```css
:root {
  --bs-black: #000000;
  --bs-white: #ffffff;
  --bs-navy: #0f1528;
  --bs-blue: #236ee5;
  --bs-cyan: #2fc3ea;
  --bs-lime: #c4ed83;
  --bs-green: #27e28d;
  --bs-magenta: #d643a9;
  --bs-ice: #f8fcff;

  /* Score colors */
  --bs-score-green: #27e28d;
  --bs-score-yellow: #f5a623;
  --bs-score-red: #d643a9;

  /* Typography */
  --bs-font: 'Inter', 'Helvetica Neue', Arial, sans-serif;
}

body {
  font-family: var(--bs-font);
  background: var(--bs-ice);
  color: var(--bs-black);
}

h1, h2, h3 {
  font-weight: 600;
  letter-spacing: -0.05em;
}

.score-green { color: var(--bs-score-green); font-weight: 600; }
.score-yellow { color: var(--bs-score-yellow); font-weight: 600; }
.score-red { color: var(--bs-score-red); font-weight: 600; }

.card {
  background: var(--bs-white);
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  padding: 20px;
}

.header {
  background: var(--bs-navy);
  color: var(--bs-white);
  padding: 16px 24px;
  border-radius: 8px 8px 0 0;
}
```
