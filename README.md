# Azure Pipeline Python Web App

A small Flask web application designed for local development and Azure Pipelines container builds.

## Run locally

```bash
python -m pip install -r requirements.txt
python app.py
```

Open http://localhost:8080. The health endpoint is available at http://localhost:8080/health.

## Test

```bash
python -m unittest -v
```

## Run with Docker

```bash
docker build -t pythonapp:latest .
docker run --rm -p 8080:8080 pythonapp:latest
```