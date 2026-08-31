# Django Starter

A reusable Django starter project for building modern web applications with Django and Tailwind CSS.

## Included

- Environment-based Django settings
- Django app structure under `apps/`
- Global base template
- Reusable navigation
- Tailwind CSS build and watch commands
- Custom 404 and 500 pages
- SVG favicon
- Ruff linting and formatting
- Basic Django tests
- Local SQLite development database
- Protected `.env` secrets

## Stack

- Python 3.14
- Django 6.1
- Tailwind CSS 4
- Ruff
- SQLite for local development
- python-dotenv
- Git / GitHub

## Project structure

```text
django-starter/
├── apps/
│   └── core/
├── config/
├── static/
│   ├── css/
│   ├── images/
│   │   └── favicon.svg
│   └── src/
├── templates/
│   ├── includes/
│   │   └── navbar.html
│   ├── 404.html
│   ├── 500.html
│   └── base.html
├── .env.example
├── .gitignore
├── manage.py
├── package.json
├── pyproject.toml
└── requirements.txt
