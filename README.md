# AEO Analyzer — UAE Accounting & VAT Firms

Measures how visible UAE accounting, VAT and corporate-tax firms are inside AI-generated answers
(ChatGPT, Gemini, Perplexity, Claude), explains why, and recommends fixes.

> **AEO (Answer Engine Optimization):** getting a brand mentioned or recommended inside LLM answers,
> rather than ranking in a list of search links.

## Status

🚧 Week 1: building the first vertical slice (one prompt → one provider → stored responses → mention rate).

## How it works (planned)

1. Run a library of prompts (e.g. *"best accounting firm in Dubai for startups"*) across several LLMs, several times each.
2. Parse responses for brands mentioned, rank order, sentiment and cited URLs.
3. Compute mention rate, average position, share of voice and citation sources.
4. Audit the firm's website (schema.org, FAQ coverage, headings, entity clarity).
5. Generate a prioritized fix list and draft FAQ content.
6. Show it all in a dashboard with trends and a PDF report.

## Tech stack

- **Backend:** Python 3.11+, FastAPI, SQLAlchemy, PostgreSQL (Docker)
- **LLM providers:** OpenAI and Gemini first, behind a common interface; Anthropic and Perplexity later
- **Later:** Celery + Redis, Playwright / BeautifulSoup + `extruct`, Next.js + Recharts

## Project structure

```
backend/
  app/
    models/      SQLAlchemy models
    providers/   one file per LLM provider, common interface
    services/    runner, parser, metrics
    api/         FastAPI routes
    core/        config, DB session
  scripts/       one-off scripts (e.g. the first vertical slice)
  tests/
frontend/        later
data/            prompts.json, brands.json, labeled eval set
docs/
```

## Setup

```bash
cp .env.example .env   # then fill in your API keys and model names
```

Run instructions for the vertical slice will be added once it exists.
