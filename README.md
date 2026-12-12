# ai-engineering-lab

## Run the API

From the repository root, start the development server with:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8001
```

The root endpoint (`/`) returns `{"status": "ok"}`.