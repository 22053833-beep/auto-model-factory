# Auto Model Factory

A polished, self-hosted AutoML workspace for turning tabular data into trained, comparable, and exportable models.

## Features

- CSV dataset upload and automatic schema profiling
- Classification and regression experiment configuration
- Parallel training with several scikit-learn model families
- Live run status and evaluation metrics
- Model leaderboard and feature-importance summaries
- Model artifact export as a portable joblib bundle
- SQLite persistence with a responsive React dashboard

## Quick start

### Docker

```bash
docker compose up --build
```

- Web app: http://localhost:5173
- API: http://localhost:8000
- API documentation: http://localhost:8000/docs

### Local development

```bash
# Backend
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload --host 0.0.0.0 --port 8000

# Frontend
cd frontend
npm install
npm run dev
```
