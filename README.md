# AI Meeting Intelligence Platform

Real-time meeting transcription with speaker diarization, LLM-powered summaries & action items, semantic search, and task-manager integrations.

**Tech stack**
- Transcription: Deepgram (primary) / faster-whisper + pyannote (fallback)
- LLM: OpenAI / Anthropic (structured JSON output)
- Vector store: pgvector (Postgres) or Pinecone
- Backend: FastAPI + WebSockets
- Auth: OAuth 2.1 + PKCE, short-lived live session tokens
- Task managers: Linear, Asana, Jira (adapter pattern)

## Quick start (dev)

```bash
cp .env.example .env          # fill keys
docker compose up -d          # Postgres + Redis
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## Core features

1. **Live transcription** – WebSocket audio stream → Deepgram diarization → real-time segments
2. **Speaker identification** – map diarization labels to known participants
3. **Post-meeting summary** – LLM extracts decisions + action items assigned to speakers
4. **Semantic search** – vector embeddings over transcript chunks, scoped by team ACL
5. **Task push** – one-click (or auto) push of action items into connected task managers

## Security highlights

- Every transcript/segment query is filtered by team membership
- Live session tokens are short-lived, meeting-bound, and revocable
- Task-manager OAuth uses Authorization Code + PKCE only
- No cross-team data leakage by design

See `app/security/` and the comments in the services for the concrete controls.
