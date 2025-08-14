# FTMO Trading Journal (FastAPI)

Minimal API to log trades and compute quick stats.

![status](https://img.shields.io/badge/status-active-brightgreen) ![license](https://img.shields.io/badge/license-MIT-blue)

## ✨ Features
- Add/list trades (symbol, direction, size, entry/exit, notes)
- Auto PnL calculation (long/short)
- Summary stats endpoint: count, win rate, avg PnL
- Interactive Swagger UI at `/docs`

## 🚀 Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
# open http://127.0.0.1:8000/docs
```

## 🧪 Example
```bash
curl -X POST http://127.0.0.1:8000/trades -H "Content-Type: application/json" -d '{
  "symbol":"XAUUSD","direction":"long","size":1,"entry":2400,"exit":2410
}'
```

## 📦 Tech
FastAPI • SQLModel • SQLite • Pydantic • Uvicorn

## 🗺️ Roadmap
- JWT auth
- Filters & pagination
- Upload screenshots
- Export CSV
