# Django setup

This directory contains the Django project skeleton only. It is ready for the backend implementation to begin later, but it does not yet define product models, authentication flows, or workspace APIs.

## Run locally

Requires Python 3.14 and pip. SQLite is used by default. Set `DATABASE_URL` to a PostgreSQL connection URL to use PostgreSQL.

```sh
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

The health endpoint is `GET /api/v1/health/`. Django admin is available at `/admin/` after creating a development admin account with `python manage.py createsuperuser`.

## Configuration

- `DJANGO_SECRET_KEY`: Django signing key. The built-in fallback is for local development only.
- `DJANGO_DEBUG`: defaults to `true` for local development.
- `DJANGO_ALLOWED_HOSTS`: comma-separated hosts; defaults to `127.0.0.1,localhost`.
- `DATABASE_URL`: optional PostgreSQL URL, for example `postgresql://user:password@localhost:5432/architecture_assist`.

The next step is to agree when backend product implementation should begin and then add the first application models and API routes against the existing design documents.
