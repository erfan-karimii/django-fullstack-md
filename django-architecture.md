---
trigger: model_decision
description: General Django backend architecture rules for app structure, models, migrations, service/selector layers, caching, background jobs, and external integrations.
---
# General Django Architecture Rules

## 1. Project & App Boundaries
- Organize code into cohesive domain apps with clear ownership; keep shared primitives (base models, utilities, common mixins) in a dedicated shared app (e.g., `core` or `common`).
- Avoid circular imports between apps
- Keep settings split by environment (`base.py`, `local.py`/`dev.py`, `prod.py`) driven by environment variables.

## 2. Layered Responsibility
Follow a predictable request lifecycle:
1. `urls.py` — clean, named URL patterns with app namespaces (`app_name`).
2. `views.py` — HTTP concerns only (auth, permissions, form/input handling, status codes, template selection).
3. `forms.py` — input parsing and field-level validation.
6. `models.py` — data integrity, constraints, indexes, and lightweight domain properties (no HTTP requests or external I/O inside `save()`).




