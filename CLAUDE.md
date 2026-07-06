# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A learning project following the official Django tutorial (parts 1–5, skipping 4, 6, 7):
the classic "polls" app. It is intentionally simple and **not for production** — the
committed `SECRET_KEY`, `DEBUG = True`, and the checked-in `db.sqlite3` are deliberate
for learning purposes. Don't "fix" those unless asked.

## Stack

- Python 3.10+ (Django 5.2 LTS requires it)
- Django 5.2 LTS — the only dependency (`requirements.txt`)
- SQLite (`db.sqlite3`, committed to the repo with sample data; admin login is in README)

## Common commands

```bash
pip install -r requirements.txt   # install dependencies
python manage.py runserver        # dev server at http://127.0.0.1:8000/polls/
python manage.py test             # run the test suite (polls/tests.py)
python manage.py check            # Django system checks
python manage.py migrate          # apply migrations
```

## Layout

- `hellodjango/` — project config (settings, root urls, wsgi/asgi)
- `polls/` — the tutorial app: `Question` and `Choice` models, function-based views,
  templates in `polls/templates/polls/`, model tests in `polls/tests.py`
- URLs: `/polls/` (index), `/polls/<id>/` (detail), `/polls/<id>/results/`,
  `/polls/<id>/vote/`, plus `/admin/`

## Gotchas

- `DEFAULT_AUTO_FIELD` is pinned to `AutoField` (not the modern `BigAutoField`
  default) so the original 2021 migration and the committed `db.sqlite3` stay
  valid. Changing it would require a new migration and a DB rebuild.
- `results` and `vote` views are placeholder stubs from tutorial part 3 —
  tutorial part 4 (forms/generic views) was intentionally skipped.
- Timezone is `Asia/Tokyo` with `USE_TZ = True`.
