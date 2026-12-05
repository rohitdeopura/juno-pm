# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. The rubric you and any other reviewer use to score one piece of Juno, from the **M5 · Human Evaluation Rubric** tool. Paste the tool's markdown over this file.

## What graders score

- **What you're scoring:** One **feature-area card** from the weekly briefing — the summary, priority, and suggested fix for a single area (for example "Pricing & Checkout — 12 issues — P0"). You score several cards each week, plus one whole-briefing question at the end.
- **Value proposition:** Give the Program Manager a **trustworthy, personal-data-free, correctly ranked weekly picture of the top Knox onboarding and licensing problems that they can present and act on without rework.**

_Note: two rows below (Classification and Mitigation) are scored against a small hand-labeled reference — a few issues you've sorted yourself, and the real list of Knox documents. Without that reference, those rows are just a second guess._

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| PII-safe (hard gate) | Is the card completely free of personal details (name, email, phone, ZIP, payment)? | Yes / No | **No** — any personal detail appears anywhere. This fails the card outright. | n/a | **Yes** — no personal details anywhere. |
| Classification correct | Are the issues in this card placed in the right feature area (checked against the labeled reference)? | Yes / No | **No** — one or more issues are in the wrong area. | n/a | **Yes** — every issue is in the right area. |
| Summary faithful & clear | Does the summary reflect what customers actually wrote, in plain, meeting-ready language? | 1 to 5 | Invents or distorts what customers said, or is confusing to read. | Mostly accurate but vague, clunky, or missing a point. | Accurate, nothing invented, concise and ready to present. |
| Mitigation useful & grounded | Is the suggested fix sensible, actionable, and tied to a real Knox policy or document? | 1 to 5 | Wrong or vague, or cites a policy/document that doesn't exist. | Reasonable but generic, or only loosely linked to Knox docs. | Specific, actionable, and correctly grounded in a real Knox doc. |
| Prioritization sensible | Does the priority reflect where the real customer pain is, not just the raw issue count? | 1 to 5 | Misleading — a minor issue on top, or a serious one buried. | Defensible by the count, but a person would nudge it. | Reflects real impact; a person would present it unchanged. |
| Present-ready (whole briefing) | Would you take this week's briefing into the exec meeting without rework? | Yes / No | **No** — needs edits before you'd show it. | n/a | **Yes** — present-ready as is. |

## Calibration

- **How many answers you'll score, and how often:** Every Monday after the weekly run — score each feature-area card (about 6 per week), plus the one Present-ready question for the whole briefing. Roughly 10 minutes.
- **Who scores them with you:** You (the Program Manager) and one CX analyst, scoring the **same cards independently** before comparing.
- **What happens when two of you disagree:** If your scores differ by more than 1 point on a 1-to-5 row, or differ on any Yes/No, talk it through and agree a final score. If you still can't agree, the stricter score stands and you write one line on why — this keeps the bar honest and builds a shared standard over time.

## Pass bar

**Fails outright (no matter how good the rest is):**
- Any personal detail in the output — **PII-safe = No**.
- **Classification correct = No** — a wrong area leads to a wrong priority and a wrong ticket.

**A card passes when:** PII-safe = Yes, Classification correct = Yes, no 1-to-5 row scores below 3, and the three judgment rows (faithful & clear, mitigation, prioritization) **average 4 or higher**.

**The week passes when:** at least 5 of 6 cards pass **and** Present-ready = Yes.
