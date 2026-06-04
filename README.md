# Resume–JD Fit Analyzer (Agentic n8n Workflow)

An agentic hiring-triage workflow built in **n8n**. A recruiter submits a candidate's
resume and a job description through a form; the workflow extracts structured data,
scores the fit, decides a routing category with deterministic rules, drafts a
personalized candidate email, and routes the result — sending strong candidates to a
**human-in-the-loop approval** step before anything is sent.

> Submitted for: *Agentic Workflow Design and n8n Demo* assignment.
> Area chosen: **Placement / Career — JD–Resume Fit Analyzer**.

## 🎥 Demo Video
A recorded walkthrough (problem → workflow → live sample run → design decisions) is
submitted separately as a Google Drive link, per the assignment's submission format.
<!-- Optional: paste the shareable Drive link here if you'd like it in the repo too. -->

## 📸 Screenshots
| Workflow | Agents (live run) | Evaluator output |
|---|---|---|
| ![Full canvas](docs/screenshots/01-full-canvas.png) | ![Agents](docs/screenshots/02-agents-and-execution.png) | ![Evaluator JSON](docs/screenshots/03-evaluator-output.png) |

| Sheet log | Approval email |
|---|---|
| ![Sheet row](docs/screenshots/04-sheet-row.png) | ![Approval email](docs/screenshots/05-approval-email.png) |

---

## 1. Problem Statement

| | |
|---|---|
| **User** | Campus placement cell / startup recruiter screening many applicants per role. |
| **Pain point** | Manually reading every resume against a JD is slow, inconsistent, and biased by fatigue. Strong candidates get missed; weak ones still consume reviewer time; no one gets timely feedback. |
| **Why it matters** | Faster, *consistent*, explainable first-pass screening + every applicant gets a respectful, useful response. |
| **Expected output** | A structured evaluation (score + matched/missing skills + reasoning), a logged row in a tracker sheet, a tailored candidate-email draft, and an automatic routing decision — with humans approving high-impact (interview-invite) actions. |

**Explicitly NOT a chatbot:** the system makes a *decision* and takes *actions* (log, route, draft, request approval), not just a single prompt reply.

---

## 2. Problem → Workflow Mapping

| Stage | Type | What it does |
|---|---|---|
| Form submission | Input / Tool | Collects candidate name, email, job title, JD, resume text. |
| Validate Input | **Deterministic** | Guards required fields & min lengths *before* spending AI tokens. |
| IF Input Valid? | **Deterministic branch** | Routes invalid submissions to a fallback. |
| Agent 1 – Extractor | **AI (role: extractor)** | Resume + JD → structured JSON (skills, years, must-haves…). |
| Agent 2 – Fit Evaluator | **AI (role: evaluator)** | Compares profile vs requirements → `fit_score` + matched/missing + reasoning. |
| Categorize & Route | **Deterministic** | Maps score → Strong / Moderate / Weak; sets `requires_human_approval`. |
| Agent 3 – Email Drafter | **AI (role: writer)** | Drafts a category-appropriate candidate email + internal note. |
| Switch | **Deterministic routing** | Sends each category down its own path. |
| Log to Google Sheets | Tool | Appends a tracker row (all 3 paths). |
| Notify Recruiter | Tool + **Human-in-the-loop** | Strong only: emails recruiter the draft for approval before sending. |

---

## 3. Where AI is used vs. Deterministic logic

**AI is used only where judgement/language is required:**
- Extracting messy free-text resumes/JDs into clean structured data.
- Calibrated reasoning to produce a fit score and explanation.
- Writing a personalized, tone-appropriate candidate email.

**Deterministic logic keeps control:**
- Input validation & fallback (never call AI on garbage input).
- Score → category thresholds (Strong ≥ 75, Moderate 50–74, Weak < 50). These are
  *business rules*, not something the AI is trusted to decide freely.
- Routing (Switch) and the human-approval gate for high-impact actions.

This split is intentional: **AI reasons; code controls.** Thresholds live in code so they
can be tuned/audited without touching prompts, and so the same score always produces the
same routing decision.

---

## 4. Agentic Practices Demonstrated

- ✅ **Role definition** — three agents with single, clear responsibilities (Extractor, Evaluator, Drafter).
- ✅ **Task decomposition** — extraction → evaluation → drafting are separate steps, not one mega-prompt.
- ✅ **Structured outputs** — every agent is constrained by a JSON schema (Structured Output Parser).
- ✅ **Tool use / integrations** — Form trigger, Google Sheets, Email (SMTP).
- ✅ **Routing / branching** — Switch on category; IF on validity.
- ✅ **Deterministic checks** — validation, thresholds, approval flag.
- ✅ **Human-in-the-loop** — recruiter approves strong candidates before outreach.
- ✅ **Fallback / error handling** — invalid input is caught and explained, never sent to AI.

---

## 5. How to Run

1. Open n8n → **Workflows → Import from File** → `workflow/resume_jd_fit_analyzer.json`.
2. Add credentials and re-select them on the nodes that show a red badge:
   - **Groq Chat Model** → your free Groq API key (model `llama-3.3-70b-versatile` by default). Get a key at https://console.groq.com/keys
   - **Log: Strong / Moderate / Weak** → Google Sheets OAuth2; set the Sheet ID
     (`REPLACE_WITH_GOOGLE_SHEET_ID`) and a sheet/tab named `Applications` with the
     header columns listed in `samples/sheet-columns.txt`.
   - **Notify Recruiter** → SMTP credential; set real `fromEmail` / `toEmail`.
3. Click the **Form: New Application** node → **Test step** to open the form URL.
4. Paste a sample from `samples/sample-input.json` and submit.
5. Watch the execution flow down the matching branch.

> After import, n8n may ask you to re-pick the LLM model and credentials — this is normal
> for shared workflow JSON and does not affect the logic.

---

## 6. Repo Contents

```
resume-jd-fit-analyzer/
├── README.md                     ← this file (problem + workflow summary)
├── CONTRIBUTION.md               ← individual contribution note
├── workflow/
│   └── resume_jd_fit_analyzer.json   ← importable n8n workflow
├── docs/
│   ├── problem-statement.md
│   ├── workflow-explanation.md
│   ├── loom-video-script.md      ← 5–8 min narration script
│   └── screenshots/README.md     ← what to capture
└── samples/
    ├── sample-input.json         ← 3 sample candidates (strong/moderate/weak)
    ├── sample-output.json        ← example structured outputs
    └── sheet-columns.txt         ← Google Sheet header row
```

---

## 7. Limitations & Future Improvements

- Scoring depends on resume/JD quality; very sparse resumes under-score.
- Thresholds are static — could be made role-specific or learned from recruiter overrides.
- The human-approval step is currently *notify-then-act-manually*; a true callback
  (n8n `Wait`/approval webhook) would let the recruiter approve/reject inline.
- Could add a deduplication / re-applicant check against the Sheet before scoring.

---

## 8. Deliverables Checklist

- [x] Problem statement (`docs/problem-statement.md` + above)
- [x] Workflow explanation (`docs/workflow-explanation.md`)
- [x] Exported n8n workflow JSON (`workflow/`)
- [x] Sample input/output (`samples/`)
- [x] README (this file)
- [x] **Demo video** — recorded and uploaded to Google Drive (submitted separately)
- [x] **Screenshots** — in `docs/screenshots/`
