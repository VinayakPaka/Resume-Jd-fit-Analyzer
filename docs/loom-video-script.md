# Loom Video Script (5–8 min)

Read this aloud while sharing your screen with the n8n canvas open. Timings match the
assignment's suggested structure. Speak naturally — these are talking points, not a
word-for-word teleprompter.

---

## 0:00–0:45 — Problem & target user
> "Hi, I'm [your name]. I built an agentic workflow in n8n called the **Resume–JD Fit
> Analyzer**. The user is a placement coordinator or recruiter who gets a flood of
> applications per role. Reading every resume against a job description by hand is slow,
> inconsistent, and gives candidates no feedback. My workflow does a fast, consistent,
> *explainable* first-pass screen — and importantly, it keeps a human in control of the
> high-impact decisions. This is not a chatbot: it makes a decision and takes actions."

## 0:45–1:15 — Why I chose this problem (from the assignment's list)
> "I picked this from the **Placement / Career** area in the assignment — specifically the
> *JD–resume fit analyzer* idea. Three reasons. First, it's a problem I personally relate to
> as a student going through placements, so I understand the pain on both sides — the
> recruiter drowning in resumes and the candidate who never hears back. Second, it's a
> genuine *decision-and-action* problem, not a Q&A bot — which fits the assignment's rule
> that this shouldn't be a simple chatbot. And third, it naturally needs the **full agentic
> toolkit**: multiple specialised agent roles, structured JSON outputs, deterministic
> thresholds, routing, a human-in-the-loop gate, and real integrations. So instead of
> forcing those concepts onto a toy problem, this one demands them — which let me
> demonstrate everything the rubric asks for in one coherent, realistic workflow."

## 1:15–1:45 — Problem → workflow breakdown
> "I broke the problem into stages. First a **deterministic guard** validates the input.
> Then **three AI agents**, each with one job: an **Extractor** turns the messy resume and
> JD into structured data; an **Evaluator** scores the fit; a **Drafter** writes the
> candidate email. Between and after them, **deterministic code** decides the category from
> thresholds and routes the result. The principle is simple: **AI reasons, code controls.**"

## 1:45–3:30 — Walk the nodes (point at each on the canvas)
> "Starting from the left:
> - **Form** collects name, email, job title, JD, and resume.
> - **Validate Input** — a Code node — checks required fields and minimum lengths, so we
>   never waste AI calls on empty input. **IF Input Valid?** sends bad input to a
>   **Fallback** that returns a clear error.
> - **Agent 1: Extractor** — a Basic LLM Chain with a **Structured Output Parser**, so it
>   can only return JSON matching my schema: skills, years, must-haves, and so on.
> - **Agent 2: Fit Evaluator** takes that structured data and returns a calibrated score
>   from 0 to 100 plus matched skills, missing skills, and reasoning — again schema-locked.
> - **Categorize & Route** — Code — applies my business thresholds: 75-plus is Strong,
>   50 to 74 Moderate, below 50 Weak. It also sets a `requires_human_approval` flag.
> - **Agent 3: Email Drafter** writes a candidate email whose tone matches the category.
> - **Switch** routes by category to three branches. Each logs a row to **Google Sheets**.
>   The Strong branch *also* emails the recruiter the draft for **approval before it's
>   sent** — that's my human-in-the-loop gate.
> Notice the one shared **Groq model** node wired into all three agents."

## 3:30–5:30 — Run a sample
> "Let me run the strong sample — Aarav, a backend engineer with all the must-have skills.
> I open the Form, paste the input, submit... You can see it flow: validated, extracted
> into clean JSON, scored at around ninety, categorized **Strong**, a draft interview
> invite written, a row added to the sheet, and an approval email sent to the recruiter —
> the candidate is *not* auto-emailed.
> Now the weak sample — Rohan, a fresh grad with no backend experience. Same pipeline, but
> the score is low, it routes to **Weak**, logs as archived, and the drafter writes a kind
> rejection with upskilling suggestions. Same workflow, different deterministic route."

## 5:30–7:00 — AI vs deterministic, and why
> "The design decision I'm most deliberate about is the split. **AI** handles the three
> things that genuinely need judgement or language: parsing free text, scoring fit, and
> writing the email. **Deterministic code** handles everything that must be reliable and
> auditable: validation, the score-to-category thresholds, routing, and the approval gate.
> I kept thresholds in code — not in a prompt — so they're stable and tunable, and so the
> same score always produces the same decision. And no AI action that affects a real person
> goes out without a human approving it."

## 7:00–8:00 — Limitations & improvements
> "Limitations: scoring depends on resume quality, and thresholds are static. Next steps:
> make thresholds role-specific, add a real approval *callback* with an n8n Wait node so the
> recruiter approves inline, and dedupe re-applicants against the sheet. That's the
> Resume–JD Fit Analyzer — thanks for watching."

---

### Recording tips
- Pre-load the sample input so you don't type live.
- Do one successful run before recording so credentials are warm.
- If a live AI call is slow, you can show a previous successful execution from the
  **Executions** tab instead.
