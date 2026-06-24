# py-port-ai-default

FastAPI with **no port signal at all** — no `EXPOSE`, no `docker-compose.yml`,
no `.env`, no Procfile, no explicit `--port`.

## Expected on deploy
**Port inference falls all the way to the AI fallback → FastAPI default 8000.**
With nothing else to go on, the platform should detect FastAPI and apply its
default port (8000), deriving the start command itself. Verify the inferred port
is 8000.

## Run
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```
