# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Notes web application — Django REST Framework backend + React (Vite) SPA frontend, MySQL database. The backend is under `backend/` and the frontend (not yet scaffolded) will live under `frontend/`.

## Commands

All backend commands run from `backend/` with the venv activated.

```powershell
# Activate virtualenv (Windows)
.\venv\Scripts\Activate.ps1

# Run dev server
cd backend
python manage.py runserver

# Migrations
python manage.py makemigrations
python manage.py migrate

# Run all tests
cd backend
pytest

# Run a single test file
pytest notes/tests.py

# Run a single test by name
pytest notes/tests.py::TestClassName::test_method_name -v
```

pytest is configured via `pytest-django`; `DJANGO_SETTINGS_MODULE` defaults to `config.settings` (set via `manage.py`). No separate `pytest.ini` exists yet — add one to `backend/` if needed.

## Architecture

### Backend (`backend/`)

- `config/` — Django project package: `settings.py`, `urls.py`, `wsgi.py`, `asgi.py`
- `notes/` — single Django app; all business logic lives here
- All API routes are mounted under `/api/` (see `config/urls.py`)
- Media files (uploaded images) are served from `backend/media/`

**Auth:** JWT via `djangorestframework-simplejwt`. Access token = 15 min, refresh token = 7 days. All endpoints require `IsAuthenticated` by default except the register/token endpoints.

**DRF defaults:** `JWTAuthentication`, `IsAuthenticated`, plus `DjangoFilterBackend`, `SearchFilter`, and `OrderingFilter` on every ViewSet.

### Planned data models (in `notes/models.py`)

`UserProfile` (OneToOne → User, avatar), `Category` (name, color HEX, owner FK), `Tag` (name, owner FK), `Note` (title, content Markdown, owner FK, category FK nullable, tags M2M, image, reminder\_at, is\_pinned).

Every model uses the logged-in user as `owner`; queryset filtering must always scope to `request.user`.

### Frontend (`frontend/`) — not yet scaffolded

React + Vite + React Bootstrap. Key planned components: `Navbar`, `NoteList`, `NoteEditor`, `MarkdownPreview`, `CategoryFilter`, `ReminderModal`, `LoginPage`, `RegisterPage`. Global state via React Context API (auth tokens, active note). HTTP via `axios`. Tokens stored in `localStorage`; 401 responses trigger automatic token refresh then retry, falling back to `/login`.

### Database

MySQL, database name `Cra53061`, running on `localhost:3306`. The `mysqlclient` Python package bridges Django to MySQL.

## Key Design Decisions

- Auto-save on the frontend uses 1-second debounce on PUT requests.
- Notes support a single attached image (`ImageField`) and Markdown content.
- `is_pinned` notes always appear at the top of list responses — enforce this with `ordering` in the ViewSet queryset.
- Target backend test coverage: 70% (pytest-django, unit tests for models/serializers + integration tests for API endpoints).
