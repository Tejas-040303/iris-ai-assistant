# IRIS — Intelligent Responsive Interface System

A voice-first assistant built as a service. IRIS takes audio in, transcribes it, reasons over it with a language model, keeps the conversation in vector memory, and speaks the answer back — behind a FastAPI server that ships with its own Postgres, Redis and Docker stack.

---

## What it does

1. **Listen** — speech is captured and transcribed in `src/speech/stt.py`.
2. **Think** — the request is routed through the assistant core (`src/core/iris.py`) and a hybrid reasoning layer (`src/core/hybrid_intelligence.py`) that pairs the language model with retrieval over stored memory.
3. **Remember** — conversations and documents are embedded and kept in ChromaDB (`src/memory`), so follow-up questions carry context.
4. **Speak** — the reply is synthesised to audio in `src/speech/tts.py` and returned to the client.

A browser test page is served at `/voice_interface`, so the whole round-trip can be tried without writing a client.

## Stack

| Layer | Technology |
| :--- | :--- |
| Service | FastAPI 0.104 · Uvicorn · WebSockets |
| Reasoning | OpenAI 1.3 · LangChain 0.0.350 |
| Speech | SpeechRecognition 3.10 (STT) · gTTS 2.4 (TTS) · pydub |
| Memory | ChromaDB 0.4.18 · sentence-transformers |
| Storage | PostgreSQL 15 (SQLAlchemy 2.0) · Redis 5 |
| Web tools | requests · BeautifulSoup4 · Selenium |
| Quality | pytest · black · flake8 · mypy |

## Run it

### With Docker

```bash
docker compose up --build                              # app + Postgres + Redis
docker compose -f docker-compose.dev.yml up --build    # development
```

The stack starts `iris-app` on **http://localhost:8000**, waits for Postgres and Redis to report healthy, and health-checks the app at `/health`.

### Locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

`main.py` starts Uvicorn on port 8000 and initialises the core through a lifespan handler.

## Endpoints

| Path | Purpose |
| :--- | :--- |
| `/health` | Liveness probe used by the compose health check |
| `/voice_interface` | Browser test page for a full voice round-trip |
| `/docs` | Interactive OpenAPI documentation |
| remainder | Defined in `src/api/server.py` |

## Configuration

| Variable | Used for |
| :--- | :--- |
| `OPENAI_API_KEY` | The language model client |
| `DATABASE_URL` | PostgreSQL connection, set in `docker-compose.yml` |
| `REDIS_URL` | Cache and session store |
| `ENVIRONMENT`, `DEBUG`, `LOG_LEVEL` | Runtime behaviour |

Keep real values in a local `.env` — it is already excluded by `.gitignore`.

## Layout

```
main.py                            entry point + lifespan
src/api/server.py                  FastAPI application factory
src/core/iris.py                   assistant core
src/core/hybrid_intelligence.py    reasoning + retrieval
src/speech/                        stt.py, tts.py
src/memory/                        vector store
src/tools/                         tool integrations (scaffold)
src/ui/                            interface assets (scaffold)
tests/                             pytest suite
docker/                            Dockerfile + nginx.conf
.github/workflows/                 CI/CD and security workflows
```

## Status

The service, the speech pipeline, the reasoning core, vector memory and the container stack are all in place. Two areas are still scaffolds — `src/tools` and `src/ui` contain only package initialisers — and the test suite covers a single module. Treat this as a working foundation rather than a finished product.

## Next

- Fill in `src/tools` with the integrations the assistant should actually call.
- Broaden `tests/` beyond the current module.
- Add an evaluation harness before changing the reasoning layer, so improvements are measurable.
