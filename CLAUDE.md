# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Spendly — a Flask-based personal expense tracker. This is a **step-by-step learning project**: the repo is intentionally scaffolded with several routes and the database layer left as unimplemented placeholders for incremental building.

## Commands

```bash
# Run the dev server (http://localhost:5001)
python app.py

# Run tests
pytest

# Install dependencies
pip install -r requirements.txt
```

There is no build step, linter, or bundler configured — plain Flask + Jinja + vanilla CSS/JS.

## Architecture

- **`app.py`** — single Flask app with all routes. Implemented: `/`, `/register`, `/login`, `/terms`, `/privacy`. Placeholder stub routes (return plain strings, not templates) marked "coming in Step N": `/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`. When implementing a stub, follow the pattern of the existing routes (render a template rather than returning a string).
- **`database/db.py`** — currently a comment-only stub describing Step 1 of the course: it should eventually expose `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (create tables with `CREATE TABLE IF NOT EXISTS`), and `seed_db()` (sample dev data). No schema exists yet.
- **`templates/base.html`** — shared layout (nav, footer, font/CSS links) with `title`, `head`, `content`, and `scripts` blocks. All pages extend this and follow the same block structure.
- **`templates/`** — `landing.html`, `login.html`, `register.html`, `terms.html`, `privacy.html`. New pages should extend `base.html` and match the existing visual style (DM Serif Display / DM Sans fonts, rupee-currency framing).
- **`static/css/style.css`** — single stylesheet for the whole site (no per-page CSS files, no framework).
- **`static/js/main.js`** — currently minimal; page-specific JS (e.g., the landing page's "how it works" modal) is inlined in the template's `{% block scripts %}` instead of separate files.
- **`.venv/`** and `expense_tracker.db` are gitignored; the SQLite DB does not exist until `init_db()` is implemented and run.

## Conventions observed in this repo

- New routes render a template via `render_template`, not raw strings — the existing stub routes returning plain strings are placeholders to be replaced, not the intended final pattern.
- Vanilla JS only — no frontend framework or JS dependencies are used anywhere in the project.
- Currency is displayed in ₹ (INR) throughout the UI.
