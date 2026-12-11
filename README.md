#resume-workflow-automation-n8n

A human-in-the-loop candidate rejection pipeline built with n8n and a local Ollama model.

Most rejection emails say "we went with other candidates", or there is no reply at all. This workflow drafts a respectful, specific email that explains job-related skill gaps and suggests how to grow. A recruiter approves every email before it is sent.

> **Status:** Prototype tested with sample data. All names, emails and company details are placeholders.

![Workflow canvas](screenshots/canvas.png)

## How it works

1. **Trigger:** a candidate's status becomes "Rejected" (a human makes this decision).
2. **Context:** the workflow gathers the CV and screening notes (mock data in test mode).
3. **Draft:** a local LLM (Ollama) writes the email, citing the specific gaps.
4. **Guardrails:** plain code (not AI) checks the draft before anyone sees it.
5. **Approval:** the recruiter receives the draft with Approve and Reject buttons.
6. **Send:** only approved drafts are emailed to the candidate.
7. **Talent pool:** the candidate is tagged for future roles with a re-engage date.

If any check fails, nothing is sent and a recruiter is alerted for manual handling.

## Key features

- **Human in the loop:** nothing reaches a candidate without one-click approval
- **Code-based guardrails:** word count (80 to 320), candidate name and company name present, gaps cited, no links, no placeholders, banned-term list
- **Local AI:** runs on Ollama, so there is no API cost and candidate data stays on your machine
- **Prompt-injection protection:** CV text is marked as untrusted so hidden instructions are ignored
- **Fail-safe:** a failed check sends a manual-review alert instead of a candidate email
- **Language-aware:** the email is written in the language set for the candidate
- **Test mode:** run the whole flow with mock data and no real ATS

## Tech stack

n8n, Ollama (local LLM), SMTP (Gmail App Password), SendGrid (live sending, not tested), a generic REST ATS API (not tested)

## Setup

1. Install [n8n](https://n8n.io) and [Ollama](https://ollama.com).
2. Pull a model, then run `ollama list` to get its exact name.
3. In n8n, import `workflow.json`.
4. Create an **SMTP** credential (Gmail address plus an App Password) and attach it to the three email nodes.
5. In the **Normalize & Config** node, set `llmModel`, `fromEmail` and `recruiterEmail`.
6. Click play on **Manual Test Start**, then click **Approve & Send** in the approval email.

## Limitations

- The ATS connection (fetching CVs, tagging candidates) is designed but **not tested live**.
- Live sending through SendGrid is **not tested**.
- Local models can be slow on a laptop, so allow a few minutes per run.
- This is not legal or HR advice. Check privacy law (such as GDPR) and keep a human in charge of hiring decisions before any real use.

## Author

Built by Revanth, a student at the School of Artificial Intelligence, Amrita Vishwa Vidyapeetham, Amaravati.
