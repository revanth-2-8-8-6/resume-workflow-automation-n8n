# Automated Candidate Rejection & Feedback Pipeline
### Orchestrated with n8n • Powered Locally by Ollama • Human-in-the-Loop

An automated recruitment workflow designed to replace cold, generic rejection notices with constructive, personalized feedback—without sacrificing data privacy or human oversight.

Built using **n8n** and a self-hosted **Ollama** model, the pipeline processes application gap analyses, drafts structured feedback, enforces deterministic code-based safety guardrails, and requires explicit recruiter approval before any email is dispatched.

---

### Key Technical Highlights
- **100% Local Inference:** Sensitive candidate data stays on-premise; no prompts or CV summaries are sent to third-party AI APIs.
- **Deterministic Guardrails:** Native JavaScript validation layer enforces word limits, checks for banned/biased terminology, verifies name/company tokens, and prevents link injection.
- **Human-in-the-Loop (HITL):** Decoupled execution pauses via resume webhooks until a recruiter signs off via a one-click review email.
- **Graceful Degradation:** Any parsing failure or guardrail violation immediately routes the application to a manual recruiter review queue.
