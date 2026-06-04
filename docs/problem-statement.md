# Problem Statement

## Who is the user?
A campus placement coordinator (or an early-stage startup recruiter) who receives a high
volume of applications for each open role and must decide, quickly and fairly, who moves
forward to an interview.

## What pain point are we solving?
First-pass resume screening is:
- **Slow** — every resume is read manually against the JD.
- **Inconsistent** — the 40th resume of the day is judged differently from the 1st.
- **Opaque** — candidates rarely learn *why* they were rejected.
- **Risky to automate naively** — you cannot let an AI silently send interview invites or
  rejections without oversight.

## Why does it matter?
A fast, consistent, explainable screen means strong candidates are not missed, reviewer
time is spent only where it adds value, and every applicant receives a respectful,
useful response — improving both hiring quality and candidate experience.

## What output should the workflow produce?
For each submission:
1. A **structured evaluation**: `fit_score` (0–100), matched skills, missing must-haves,
   strengths, gaps, reasoning, and a recommendation.
2. A **routing category**: Strong / Moderate / Weak, decided by deterministic thresholds.
3. A **tracker row** appended to a Google Sheet for the placement team.
4. A **tailored candidate-email draft** appropriate to the category.
5. For strong candidates, a **human approval request** sent to the recruiter before any
   interview invite goes out.

## Success criteria
- No AI call is made on invalid/empty input.
- The same score always yields the same routing decision (auditable).
- High-impact actions (interview invites) always pass through a human.
