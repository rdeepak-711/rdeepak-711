# Deepak R

**AI Automation Engineer** · Chennai, open to Bangalore and remote

I take slow, manual work and turn it into AI pipelines that are checked before anything ships. About three years in: enterprise automation at UiPath, then LLM pipelines at Firestorm Internet.

[Portfolio](https://rdeepak.vercel.app) · [LinkedIn](https://www.linkedin.com/in/rdeepak/) · deepakrameshh@gmail.com

---

## Work

**Firestorm Internet · Software Engineer · Jul 2025 to now**
- Built the AI content pipeline behind 80+ of the company's travel sites. Per-site build time fell from 4–10 days to a few hours. Separate LLM stages with Python checks between them, and a human gate on image selection, where the model was least reliable.
- Each model stage runs locked down (no network, shell or file discovery), enforced by a 57-assertion test; one stage's cost fell from $5.94 to $4.25 a run.
- Sole developer of [CrowdTracker](https://crowd-tracker.com) (Next.js): 108,043 users and 163,804 page views, 1 Jun to 27 Oct 2026 (GA4).

**UiPath · Associate RPA Developer · Feb 2023 to Nov 2024**
- Built the automations around a Communications Mining email classifier routing 10K+ emails a month from 200+ sources into SAP and ServiceNow.
- Led most client delivery calls.

## Projects

**[escalation-gate](https://github.com/rdeepak-711/escalation-gate)** · Python, PostgreSQL, MCP · [live](https://gate.outbuiltit.com)
Give it a GitHub issue: it finds the root cause and the open pull request that fixes it, and checks every code citation against the source. The model is used in 2 of 6 stages; the rest check or narrow its work. On HackerRank's hiring-agent it found an unreported bug, filed as issue #479 with fix PR #480 (both still open).

**[LifeDots](https://github.com/rdeepak-711/lifedots-extension)** · Chrome extension
Counts real minutes on the sites you pick for one habit. No network requests; data stays in the browser.

## How I work

I write the spec and the tests; AI coding tools write most of the code inside that harness; I read and check the result before it ships. I'm building backend and AI-system depth by hand now: an LLM quote desk in Python, with evals.

**Stack:** Python · JavaScript · Next.js · FastAPI · PostgreSQL · MySQL · Claude and OpenAI APIs · MCP · Docker · GCP · Vercel · pytest
