# Behzad Eizi

**AI Engineer (LLM & Agentic Systems) | Senior Backend Developer (Python & Laravel)**

6+ years building backend systems in Python (FastAPI) and PHP (Laravel), with the last 2 focused on production LLM pipelines and multi-agent systems. My work centers on keeping LLM features reliable, cost-controlled, and auditable using code-level guardrails, strict JSON schemas, idempotent async workers, and human-in-the-loop review.

## What I build in production

- **Call Intelligence & Deterministic Pricing (Cargo Pulse):** Built a dual-service pipeline (FastAPI + Laravel, Redis queue, idempotent jobs, FFmpeg, speech-to-text, Gemini strict JSON Schema with self-correction) that took inbound sales call coverage from ~50% missed at peak to 100%, keeping pricing logic in a deterministic Incoterm engine outside the LLM.
- **Multi-Agent Content Pipeline with Quality Gates (Prism):** Architected a Hub & Spoke publishing system (FastAPI, OpenRouter, persistent idempotent PostgreSQL state machine) with a 9-agent workflow, a cross-model-family reviewer scoring drafts against a rubric schema, Gemini Embeddings internal linking, and Telegram human-in-the-loop approval.
- **High-Volume Lead Profiling & B2B Automation:** Built a Telegram MTProto lead pipeline (E.164 normalization, rule-based filtering + batch LLM labeling) that profiled 5,000+ B2B contacts after resolving a catastrophic regex backtracking bottleneck, alongside a 7-flow self-hosted n8n content and analytics engine (~40% LinkedIn impression increase; 4,000+ impressions on a ~2,000-follower page).
- **Headless Commerce & Async Price Monitoring:** Developed a multi-tenant Laravel + Filament 3 proxy layer syncing 1,250+ products and 2,100+ images with Magento 2 REST API, plus an AsyncIO competitor price monitor with concurrency controls to prevent overselling.

## Featured Open-Source Projects

| Project | Problem Solved | Engineering Highlight | Proof |
| --- | --- | --- | --- |
| [**Rasad**](https://github.com/behzadiziy/Rasad) | LLM resume tailoring breaks trust when models invent numbers, skills, or job IDs | Code-level zero-hallucination guardrail (`tailor.py`), 1x self-correction retry, atomic SQLite Compare-and-Set state, dual Chromium PDFs (ATS + diff review), two-way Telegram HITL bot | 800+ offline `pytest` tests across 21 test modules (no network or browser) |
| [**zirnevis**](https://github.com/behzadiziy/zirnevis) | Course subtitle translators shift cue timings and translate AI terminology inconsistently | Timestamps never reach the model + deterministic fallback, course-wide AI glossary enforcement, Textual full-screen TUI review, bidirectional Persian/English wrapping | 50% lower LLM cost via Gemini Batch API + offline Ollama support; CI with `ruff`, `pyright`, and branch-coverage `pytest` |
| [**magento**](https://github.com/behzadiziy/magento) | Direct crawler-to-store imports risk pushing unverified catalog data to production | Laravel 12 intermediary staging API with manual `pending_review` approval workflow, API Key auth for crawlers, and Laravel Sanctum for operator dashboards | Controlled two-stage sync to Magento 2 |
| [**treoThings**](https://github.com/behzadiziy/treoThings) | Teams need lightweight self-hosted Kanban collaboration with role permissions | Real-time Trello-inspired board, column, and card management built with Laravel, Livewire, Tailwind CSS, and role-based board sharing | Open-source Laravel + Livewire collaboration platform |

## Core Stack

| Area | Technologies |
| --- | --- |
| **LLM & Agentic Systems** | LangGraph, LangChain, Multi-Agent Orchestration, Structured Outputs (JSON Schema), Deterministic Guardrails, Human-in-the-Loop (HITL), OpenRouter, Gemini API (incl. Batch API), Claude API, OpenAI API, Ollama |
| **RAG & Data Pipelines** | Semantic Search (`pgvector`), Embeddings, Hybrid Lexical + Semantic Deduplication, Batch LLM Labeling, Persian Text Normalization, High-Performance Regex |
| **Backend & Async Architecture** | Python (FastAPI, Pydantic v2, AsyncIO, SQLAlchemy, aiosqlite, httpx, tenacity, Prisma), PHP (Laravel, Filament 3, Livewire, Sanctum), Multi-Tenant & Event-Driven Systems |
| **Automation & Tooling** | Self-Hosted n8n, Playwright, selectolax, Scrapy, BeautifulSoup, MTProto, FFmpeg, Gotenberg, Textual (TUI), Typer (CLI) |
| **Data, DevOps & QA** | PostgreSQL, MySQL, SQLite, Redis, Docker, MinIO / S3, Linux, GitHub Actions, GitLab CI, pytest, mypy, pyright, ruff |

## Availability & Contact

Based in **Spain** | Open to **remote contract work (B2B / C2C)**

- **Email:** `eizi.behzad@gmail.com`
- **LinkedIn:** [linkedin.com/in/behzad-eizi](https://www.linkedin.com/in/behzad-eizi)
