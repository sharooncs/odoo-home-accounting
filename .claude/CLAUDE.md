# Odoo Home Accounting

Personal home accounting module for Odoo 19.

## Stack
- Odoo 19 (Community/Enterprise)
- Python 3.12+
- PostgreSQL
- OWL (Odoo Web Library) for frontend components

## Conventions
- Follow Odoo 19 coding guidelines: https://www.odoo.com/documentation/19.0/contributing/development/coding_guidelines.html
- Model names: `home.accounting.*`
- Module technical name: `home_accounting`
- Tests inside `home_accounting/tests/`
- Lint with `ruff` + `pylint-odoo`

## Deployment
- Odoo.sh project (staging + production)
- GitHub repo: `sharooncs/odoo-home-accounting`
- Push to `main` → production, push to `staging` → staging build
