# Workflow Explanation (node by node)

```
Form ─► Validate ─► IF valid? ─┬─(false)─► Fallback: Missing Input
                               │
                            (true)
                               ▼
                      Agent 1: Extractor ─► Agent 2: Fit Evaluator
                               ▼
                      Categorize & Route (deterministic)
                               ▼
                      Agent 3: Email Drafter
                               ▼
                  Switch: Route by Category
                    ├─ Strong   ─► Log: Strong ─► Notify Recruiter (approval, HITL)
                    ├─ Moderate ─► Log: Moderate
                    └─ Weak     ─► Log: Weak (Archive)
```
*(The OpenAI Chat Model node and the three Structured Output Parsers are sub-nodes wired
into the three agent nodes via the `ai_languageModel` / `ai_outputParser` connections.)*

---

### 1. Form: New Application — *Trigger / Tool*
n8n Form Trigger. Fields: Candidate Name, Candidate Email, Job Title, Job Description
(textarea), Resume Text (textarea). All required at the UI level; re-validated in code.

### 2. Validate Input — *Deterministic*
A Code node that trims fields and checks: name present, email contains `@`, title present,
JD ≥ 40 chars, resume ≥ 80 chars. Emits `valid` (boolean) and an `errors[]` array, plus
normalized fields. **Why deterministic:** never spend AI tokens — or take actions — on
malformed input.

### 3. IF Input Valid? — *Deterministic branch*
True → continue to the AI pipeline. False → Fallback.

### 4. Fallback: Missing Input — *Error handling*
A Set node that produces a clear, human-readable rejection message listing exactly what
was wrong. Demonstrates graceful failure rather than a crash.

### 5. Agent 1: Extractor — *AI, role = extractor*
Basic LLM Chain. Reads resume + JD and returns **structured JSON only** (constrained by
`Parser: Extraction`): `resume{skills, years_experience, education, past_titles}` and
`jd{must_have_skills, nice_to_have_skills, min_years, seniority}`. It deliberately does
**not** score — separation of concerns.

### 6. Agent 2: Fit Evaluator — *AI, role = evaluator*
Takes the extractor's structured output and produces a calibrated `fit_score` (0–100),
`matched_skills`, `missing_skills`, `strengths`, `gaps`, `reasoning`, `recommendation`
(constrained by `Parser: Evaluation`). Prompt rules weight must-have skills heavily and
discourage score inflation.

### 7. Categorize & Route — *Deterministic*
Code node. Clamps the score to 0–100 and applies **business thresholds**:
`≥75 → Strong`, `50–74 → Moderate`, `<75 → Weak`. Sets `status` and
`requires_human_approval`. Builds the final normalized record. **Why deterministic:**
thresholds are policy, must be auditable, and must be stable for a given score.

### 8. Agent 3: Email Drafter — *AI, role = writer*
Writes a candidate-facing email whose tone is dictated by the category (interview invite /
encouraging hold / kind rejection with upskilling tips) plus an `internal_note`
(constrained by `Parser: Email Draft`).

### 9. Switch: Route by Category — *Deterministic routing*
Three outputs keyed on `category` → each path logs to the tracker; Strong additionally
triggers human approval.

### 10. Log: Strong / Moderate / Weak — *Tool (Google Sheets)*
Append a row to the `Applications` sheet with timestamp, candidate, score, category,
status, matched/missing skills, recommendation, and the draft subject.

### 11. Notify Recruiter (Approval) — *Tool + Human-in-the-loop*
Strong path only. Emails the recruiter the candidate summary **and** the proposed
interview-invite draft, asking for approval before it is sent. This is the deliberate
human gate on the highest-impact action.

---

## AI vs Deterministic — summary table

| Concern | Handled by | Why |
|---|---|---|
| Parsing free text | AI | Language understanding |
| Fit scoring & reasoning | AI | Judgement |
| Email wording | AI | Natural language generation |
| Input validation | Code | Reliability / cost control |
| Score → category | Code | Auditable policy, stable output |
| Routing | Switch | Deterministic control |
| Approval gate | Code flag + email | Safety on high-impact actions |
