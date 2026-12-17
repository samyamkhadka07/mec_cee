# MEC CEE Quiz Application

A Flask-based Medical Education Commission CEE practice application. The source includes subject-based question handling, user sessions, quiz scoring, result and leaderboard pages, and administrative question management including CSV import/export.

## Technology
- Python and Flask
- Jinja templates and static assets
- JSON files for question, user, and score storage
- Werkzeug password-hashing utilities

## Local setup
Create a virtual environment and install dependencies:

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open the local address printed by Flask (normally http://127.0.0.1:5000).

## Data files
- questions.json — question bank.
- users.json — user records.
- scores.json — quiz scores.

Back up these files before importing or editing data. Admin CSV imports expect:

```csv
subject,question,optA,optB,optC,optD,answer,difficulty,explanation
```

The answer may be A–D or the exact option text. This is the Flask/JSON implementation, not the newer Supabase-backed MyQuiz application.