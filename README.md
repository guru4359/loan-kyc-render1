# Loan & KYC (Render-ready Starter)

This is a clean, deployable Flask starter. You can paste your existing pages and logic into this structure.

## Local run
```bash
pip install -r requirements.txt
export FLASK_APP=app.py
flask run
```

## Render deploy
- Build: `pip install -r requirements.txt`
- Start: `gunicorn app:app`