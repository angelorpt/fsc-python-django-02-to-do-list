# AGENTS.md

## Project

Bare Django 5.2.7 scaffold — no custom apps, models, views, templates, or tests yet. SQLite database.

## Quick start

```bash
source venv/bin/activate
python manage.py runserver
python manage.py migrate
python manage.py createsuperuser
```

## Type checking

Pyright configured with `django-stubs` plugin. Venv at `./venv/`.

```bash
pyright
```

## Conventions

- Create Django apps with `python manage.py startapp <name>`, then register in `INSTALLED_APPS` in `todo_project/settings.py`
- Tests go in each app's `tests.py`; run with `python manage.py test <app>`
- After adding models, run `python manage.py makemigrations && python manage.py migrate`
- No custom apps exist yet — this is a fresh scaffold
- No CI, no pre-commit, no formatter/linter config exists
