# ai-workspace

FastAPI service scaffold with Docker deployment support.

## Repository structure

```text
.
├── .dockerignore
├── .gitignore
├── app/
│   ├── __init__.py
│   ├── api.py
│   └── main.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── project.md
└── README.md
```

## Local development

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open:

- API root: http://localhost:8000/
- Health check: http://localhost:8000/health
- Swagger docs: http://localhost:8000/docs

## Docker deployment

Build and run with Docker:

```bash
docker build -t ai-workspace-api .
docker run --rm -p 8000:8000 ai-workspace-api
```

Or use Docker Compose:

```bash
docker compose up --build
```
