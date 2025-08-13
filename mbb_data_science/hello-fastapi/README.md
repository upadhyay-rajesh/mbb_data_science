# hello-fastapi

Simple FastAPI app that says hello.

## Run locally

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Docker

```bash
docker build -t hello-fastapi .
docker run -p 8000:8000 hello-fastapi
```

## API Endpoints
- `/` → `{"message": "Hello, world!"}`
- `/hello/{name}` → `{"message": "Hello, <name>!"}`
