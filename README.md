# AI Twin Fit Evaluator (Experimental)

This project is a personal AI Twin experiment:

- Accept a job description
- Compare it against structured CV + interests
- Return a structured fit evaluation
- Invite conversation (not automate hiring decisions)

It is designed for credibility and interaction (for example, LinkedIn engagement), not enterprise-grade recruitment.

## What It Returns

The evaluator returns JSON with:

- `fit_score` (0-100)
- `interest_score` (`Low` | `Medium` | `High`)
- `top_matches`
- `gaps_or_risks`
- `recommended_interview_focus`
- `short_outreach_pitch`
- `disclaimer`

## Stack

- Backend: FastAPI (`app.py`)
- LLM: OpenAI Chat Completions API
- Frontend: single-file HTML (`index.html`)
- Prompt template: `prompt.md`
- Candidate data: `cv.json`, `interests.json`
- Feedback storage: local append-only `feedback.jsonl`

## API Endpoints

- `GET /` -> serves the frontend
- `GET /health` -> health check
- `POST /fit` -> evaluate job description
- `POST /feedback` -> submit feedback/comments

## Security Model (Experiment-Grade)

Current security is intentionally lightweight but practical:

- Cloudflare Access OTP is intended as the primary access control for public exposure.
- Optional app-level secret is available with:
  - `REQUIRE_API_KEY=true`
  - `API_SHARED_SECRET=<long random string>`
- Rate limits via `slowapi`
  - default: `30/minute`
  - `/fit`: `10/minute`
  - `/feedback`: `20/minute`
- Basic input hardening:
  - control-character cleanup
  - suspicious prompt-injection phrase blocking
  - strict JSON response format from model
  - strict Pydantic schema validation before returning output
- Security headers set in middleware (CSP, frame, referrer, permissions, etc.)
- Optional origin allowlist:
  - `ENABLE_ORIGIN_CHECK=true`
  - `ALLOWED_ORIGINS=https://your-domain.example`

## Setup

1. Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Create your env file from `env.example`:

```bash
cp env.example .env
```

3. Edit `.env` with at least:

```env
OPENAI_API_KEY=sk-...
MODEL=gpt-4o-mini
REQUIRE_API_KEY=false
ENABLE_ORIGIN_CHECK=false
ALLOWED_ORIGINS=https://your-cloudflare-domain.example.com
MAX_JD_CHARS=12000
```

If you enable app-level secret auth:

```env
REQUIRE_API_KEY=true
API_SHARED_SECRET=very_long_random_string_at_least_24_chars
```

## Run Locally

```bash
uvicorn app:app --host 127.0.0.1 --port 8000
```

Open:

- [http://127.0.0.1:8000](http://127.0.0.1:8000)

## Quick API Test

```bash
curl -s http://127.0.0.1:8000/fit \
  -H "Content-Type: application/json" \
  -d '{"job_description":"We need a Senior Implementation Manager to lead complex payment integrations across enterprise clients with cross-functional ownership and architecture depth..."}'
```

If `REQUIRE_API_KEY=true`, also send:

```bash
-H "X-API-Key: <your_shared_secret>"
```

## Cloudflare Exposure Guidance

Recommended for this experiment:

- Keep app bound to `127.0.0.1`
- Expose via Cloudflare Tunnel only
- Protect route with Cloudflare Access OTP / identity policy
- Enable origin checks in app when your tunnel domain is stable

## Notes

- This is an experimental evaluator and may contain inaccuracies.
- Do not treat outputs as hiring truth; use them to trigger better conversations.
- Avoid submitting confidential or sensitive personal data in job descriptions or feedback.
