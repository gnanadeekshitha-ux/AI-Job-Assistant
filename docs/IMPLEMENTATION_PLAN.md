# AI Job Assistant — Implementation Plan

**Folder:** `ai-job-assistant/`  
**Author:** [hunnurjirao](https://github.com/hunnurjirao)  
**Audience:** B.Tech students + junior developers  

## Product summary

Upload a resume (PDF or DOCX) → get ATS score, skill gaps, 3 project ideas, and 10 mock interview Q&As with detailed explanations.

## Architecture

```
Upload (PDF/DOCX) → Extract text → LLM analysis → LLM interview prep → BigQuery-style JSON response → UI
```

Two LLM calls:
1. **Resume analysis** — ATS score, feedback, skills, gaps
2. **Interview prep** — 3 projects + 10 detailed Q&As

## Key files

| File | Purpose |
|------|---------|
| `app/main.py` | FastAPI routes |
| `app/resume_parser.py` | PDF + DOCX text extraction |
| `app/analyzer.py` | Orchestrates LLM calls |
| `app/llm/prompts.py` | English prompt templates |
| `app/static/` | Web UI |

## API response schema

- `ats_feedback` — detailed English feedback
- `mock_interview[]` — `{ question, sample_answer, explanation }` × 10

## Deploy

- Docker + Render free tier
- Env: `GEMINI_API_KEY`

See [README](../README.md) for setup instructions.
