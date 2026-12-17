# MEC CEE Quiz Application

A Flask-based Medical Education Commission CEE practice application. The source includes subject-based question handling, user sessions, quiz scoring, result and leaderboard routes, and administrative question management including CSV import/export.

## Technology
- Python and Flask
- Jinja2 templates
- JSON files for question, user, and score storage
- Werkzeug password-hashing utilities

## Local setup

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The Flask development server uses port 5000 by default.

## Data files

- questions.json — question bank.
- users.json — user records.
- scores.json — quiz scores.

Back up these files before importing or editing data. Admin CSV imports expect:

```csv
subject,question,optA,optB,optC,optD,answer,difficulty,explanation
```

## Known runtime blocker

The Flask instance is configured with `template_folder="templates"`, but the repository currently has its HTML files at the root and no `templates/` directory. Routes that render templates will fail with `TemplateNotFound` until the template path or folder structure is corrected. No runtime screenshot is included because the UI could not be launched successfully.

This is the Flask/JSON implementation, not the newer Supabase-backed MyQuiz application.