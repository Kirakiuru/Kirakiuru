# Kirill Piatakin

**AI Engineer** — I build applied LLM systems for production.

Multi-stage pipelines, prompt architecture, and evaluation loops for output quality. My focus is making generative models behave predictably: strict contracts between stages, review loops that send rejected output back with feedback, and measurable quality targets instead of vibes.

→ **[aikir.space](https://aikir.space)**

---

### What I work with

**Pipelines** — multi-stage agent design · contracts between stages · review loops and retries · handling output that passes validation but is still wrong

**Quality** — evaluation loops · scoring rubrics · keeping output variance stable across models and model versions

**Prompt architecture** — instruction-following stability · persona and memory consistency across long interactions · working inside the limits of small and quantized local models

**Engineering** — Python · asyncio · SQLAlchemy · PostgreSQL · Redis · Docker · pytest · GitHub Actions

---

### Public work

**[ai-recommendation-agent](https://github.com/Kirakiuru/ai-recommendation-agent)** — architecture spec for a four-stage LLM pipeline: Interviewer → Analyzer → Transformer → Reviewer. Each stage has a single responsibility and a strict JSON contract with the next one; the Reviewer either approves the draft or returns it to the Transformer with feedback. Written as a design document — the reasoning and the prompt architecture, not an implementation.

**[MeetBroBot](https://github.com/Kirakiuru/MeetBroBot)** — Telegram bot that collects everyone's availability, finds the overlap, and runs the vote. aiogram 3 · SQLAlchemy 2 (async) · PostgreSQL + Alembic · Redis · APScheduler · Sentry · pytest-asyncio · Docker · CI. Live at [@MeetMyBroBot](https://t.me/MeetMyBroBot).

---

### Contact

[Email](mailto:kir.volkof@gmail.com) · [Telegram](https://t.me/kikir_kir) · [LinkedIn](https://linkedin.com/in/kirill-piatakin) · [aikir.space](https://aikir.space)
