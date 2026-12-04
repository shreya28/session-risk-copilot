# Session Risk Copilot

[![CI](https://github.com/shreya28/session-risk-copilot/actions/workflows/ci.yml/badge.svg)](https://github.com/shreya28/session-risk-copilot/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

An AI layer for **continuous, post-login session security**. Authentication checks who you are at login; this project watches what happens *after* login and decides, in real time, whether a sensitive action (payment, data export, role change, account recovery) should be **allowed, challenged with MFA, or blocked**. An LLM then explains the decision, and a tool-using agent investigates flagged sessions using RAG over security playbooks.

> Inspired by the continuous session security problem space. Built as a learning project, not a production security product.

**Live demo:** [CONFIRM: Streamlit Cloud link] · **Screenshot:** [CONFIRM: add `docs/screenshot.png`]

## Architecture

```
session event
   │
   ▼
privacy.py ── pseudonymous refs only (no raw IP / email / UA to the LLM)
   │
   ▼
risk_engine.py ── deterministic signals + score ──► allow | step_up | block
   │
   ├─► llm.py      LLM explanation (prompt-engineered, JSON output)
   ├─► agent.py    tool-use agent ─────► get_session_history, get_user_baseline,
   │                                         check_geo_velocity, search_playbooks (RAG)
   └─► rag.py      TF-IDF retrieval over knowledge/*.md playbooks
```

## What it demonstrates

| Skill | Implementation |
|---|---|
| LLM applications | Explainer, investigation agent, analyst chat, REST API + Streamlit UI; provider-agnostic (Gemini free tier, any OpenAI-compatible API, or Anthropic) |
| Prompt engineering | Role, hard rules, grounding, strict JSON schema, few-shot example (`app/prompts.py`) |
| RAG | Chunked playbooks ranked by TF-IDF cosine, cited by chunk id (`app/rag.py`) |
| AI agents | Tool-calling loop with 4 tools and a bounded step budget (`app/agent.py`) |
| Automation | Event → decision → explanation → recommended response, no manual steps |
| Security design | LLM explains but never decides; tool results treated as untrusted data; privacy-first redaction |

## Run locally

```bash
pip install -r requirements.txt
export GEMINI_API_KEY=...       # optional, or any variable below; with none the app runs in offline demo mode
streamlit run streamlit_app.py  # UI
uvicorn app.main:app --reload   # API (docs at /docs)
python -m pytest -q             # tests
```

Example API call:

```bash
curl -X POST localhost:8000/v1/evaluate-action -H 'content-type: application/json' -d '{
  "user_id":"u_1","session_id":"s_1","ts":"2026-10-07T03:05:00","action":"payment",
  "ip":"95.24.18.3","country":"RU","device_id":"new-device","amount":2000}'
```

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness check |
| `POST` | `/v1/evaluate-action` | Score one session event: `allow`, `step_up` or `block`, with the signals behind it |
| `POST` | `/v1/investigate` | Run the investigation agent on a flagged event |
| `POST` | `/v1/analyst` | Free-text analyst question, answered with playbook citations |
| `GET` | `/v1/scenarios` | List built-in attack scenarios |
| `POST` | `/v1/scenarios/{name}/run` | Replay a scenario end to end |

Interactive docs are at `/docs` when the API is running.

## Configuration

All settings are read from environment variables; [`.env.example`](.env.example) lists them. The app does not load a `.env` file itself, so export the values in your shell or add them as Streamlit secrets. Never commit real keys.

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Use Google Gemini through its OpenAI-compatible endpoint |
| `LLM_API_KEY` + `LLM_BASE_URL` | Use any other OpenAI-compatible API |
| `ANTHROPIC_API_KEY` | Use Anthropic |
| `LLM_MODEL` | Override the default model |

With no key set, explanations come from templates and the agent uses a deterministic offline planner, so the whole app and the test suite run without network access.

## Project structure

```
app/
  risk_engine.py   deterministic signals and score (the only thing that decides)
  privacy.py       pseudonymises IPs, emails and user agents before anything reaches an LLM
  llm.py           provider selection and the explanation call
  agent.py         tool-calling investigation loop with a bounded step budget
  rag.py           TF-IDF retrieval over knowledge/*.md
  prompts.py       system prompts and output schemas
  service.py       glue between engine, LLM and agent
  main.py          FastAPI app
knowledge/         security playbooks used for retrieval
tests/             engine tests and LLM-provider tests with fake clients (no network)
streamlit_app.py   UI
```

## Deploy (free)

Push to GitHub → [Streamlit Community Cloud](https://streamlit.io/cloud) → select `streamlit_app.py` → add `GEMINI_API_KEY = "..."` under Secrets (free key from [Google AI Studio](https://aistudio.google.com)). Optional: `LLM_MODEL` to change the model.

## Limitations and next steps

- Free-tier LLM limits apply (rate limits); the app falls back to offline mode if a call fails.
- Rule-based scoring with hand-set weights; a real system would learn per-user baselines.
- In-memory store; production would use Redis/Postgres.
- TF-IDF retrieval; could upgrade to embeddings + a vector DB.
- Add behavioral biometrics (typing cadence), evals for the explainer, and prompt-injection tests.
