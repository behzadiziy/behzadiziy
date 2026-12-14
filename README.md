# Behzad Eizi

**AI Engineer (LLM & Agentic Systems) | Senior Backend Developer (Python & Laravel)**

12+ years building backend systems in Python (FastAPI) and PHP (Laravel), with the last 2 focused on production LLM pipelines, evaluation harnesses, and multi-agent systems. My work centers on keeping LLM features reliable, cost-controlled, and auditable using code-level guardrails, strict JSON contracts, deterministic fallbacks, idempotent async workers, and human-in-the-loop review.

## What I Build in Production

- **Call Intelligence & Deterministic Pricing (Cargo Pulse):** Built a dual-service pipeline (FastAPI + Laravel, Redis queue, idempotent jobs, FFmpeg, speech-to-text, Gemini strict JSON Schema with self-correction) that took inbound sales call coverage from ~50% missed at peak to 100%, keeping pricing logic in a deterministic Incoterm engine outside the LLM.
- **Multi-Agent Content Pipeline with Quality Gates (Prism):** Architected a Hub & Spoke publishing system (FastAPI, OpenRouter, persistent idempotent PostgreSQL state machine) with a 9-agent workflow, a cross-model-family reviewer scoring drafts against a rubric schema, Gemini Embeddings internal linking, and Telegram human-in-the-loop approval.
- **High-Volume Lead Profiling & B2B Automation:** Built a Telegram MTProto lead pipeline (E.164 normalization, rule-based filtering + batch LLM labeling) that profiled 5,000+ B2B contacts after resolving a catastrophic regex backtracking bottleneck, alongside a 7-flow self-hosted n8n content and analytics engine (~40% LinkedIn impression increase; 4,000+ impressions on a ~2,000-follower page).
- **Headless Commerce & Async Price Monitoring:** Developed a multi-tenant Laravel + Filament 3 proxy layer syncing 1,250+ products and 2,100+ images with Magento 2 REST API, plus an AsyncIO competitor price monitor with concurrency controls to prevent overselling.

## Pinned Open-Source Projects

| Project | Problem Solved | Engineering Highlight | Proof |
| --- | --- | --- | --- |
| [**idiomo**](https://github.com/behzadiziy/idiomo) | Naive LLM subtitle translators shift timestamps, output stiff cue-by-cue calques, lose character voice/register, and break reading speed or RTL rules | Cross-cue localization engine (`.srt`/`.vtt`/`.ass`) across **14 dialects** (Spanish, Arabic, German, Romanian) and `film` / `education` packs; **7-layer Markdown prompt composer**, native-editor polish pass, character T-V & glossary memory, Netflix/Amazon/YouTube CPS profiles, Arabic/bidi typography hygiene, and Python-side timing lock with deterministic source fallback | Automated **MQM eval harness** (`idiomo eval`) with baseline deltas, 50% lower cost via Gemini Batch API + offline Ollama, full-screen Textual review TUI, and cross-OS CI (Linux/macOS/Windows, Python 3.10–3.13) with `ruff`, `pyright`, and branch-coverage `pytest` across 25 test modules |
| [**rolepulse**](https://github.com/behzadiziy/rolepulse) | Job aggregators drown in noise (~95% irrelevant across ~2,400 postings/crawl), mislabel country-locked "Remote" roles, and burn LLM budget on unfiltered feeds | Strictly layered multi-track aggregator watching **17 job boards + auto-discovered company ATS boards** (Greenhouse, Lever, Ashby, Workable, Recruitee, SmartRecruiters); two-stage pipeline (free keyword recall gate → optional OpenRouter LLM classification, real-location/salary/visa extraction, and per-track CV-hash-cached 0–100 fit scoring); strict JSON retry + keyword fallback, SQLite dedupe & daily USD spend-cap ledger, Google Sheets sync, and daily Telegram reports | Zero-network `pytest` suite across 9 test modules (domain rules, strict filters, LLM safety rails, providers, storage), dry-run cost estimator (`--estimate`), fit-score calibration report (`--fit-report`), and hardened `systemd` timer deployment |
| [**treoThings**](https://github.com/behzadiziy/treoThings) | Teams need a lightweight, self-hosted Kanban workspace with real-time updates and granular sharing permissions | Trello-inspired board, column, and card collaboration built with **Laravel, Livewire, Tailwind CSS, MySQL, and Laravel Breeze**, featuring drag-and-drop reordering, task completion, a friend system, and role-based board permissions | MIT-licensed Laravel + Livewire app with PHPUnit Feature/Unit tests and GitHub Actions CI |

## Core Stack

| Area | Technologies |
| --- | --- |
| **LLM, Agents & Evals** | LangGraph, LangChain, Multi-Agent Orchestration, Structured Outputs (JSON Schema), Deterministic Guardrails, MQM & Rubric Evals, Cost-Capped & Cached LLM Pipelines, Human-in-the-Loop (HITL), OpenRouter, Gemini API (incl. Batch API), Claude API, OpenAI API, Ollama |
| **RAG & Data Pipelines** | Semantic Search (`pgvector`), Embeddings, Hybrid Lexical + Semantic Deduplication, Batch LLM Labeling, Arabic/Persian & Bidi Text Normalization, High-Performance Regex |
| **Backend & Web** | Python (FastAPI, Pydantic v2, AsyncIO, SQLAlchemy, aiosqlite, httpx, tenacity, Prisma), PHP (Laravel, Filament 3, Livewire, Breeze, Sanctum), Tailwind CSS, Multi-Tenant & Event-Driven Systems |
| **Automation & Tooling** | Self-Hosted n8n, Playwright, selectolax, Scrapy, BeautifulSoup, `curl_cffi`, MTProto, FFmpeg, Gotenberg, Textual (TUI), Typer (CLI) |
| **Data, DevOps & QA** | PostgreSQL, MySQL, SQLite, Redis, Docker, MinIO / S3, Linux (`systemd`), `uv`, GitHub Actions, GitLab CI, `pytest`, PHPUnit, `mypy`, `pyright`, `ruff` |

## Availability & Contact

Based in **Spain** | Open to **remote contract work (B2B / C2C)**

- **Email:** `eizi.behzad@gmail.com`
- **LinkedIn:** [linkedin.com/in/behzad-eizi](https://www.linkedin.com/in/behzad-eizi)
