---
trigger: always_on
---
# General Django Engineering Standards

## 1. Planning & Execution Gate
- Inspect existing project structure, settings, dependencies, and tests before proposing changes.
- For any task touching more than one file, changing database schemas, modifying auth/payments, or altering layout architecture, present a concise implementation plan (files to touch + approach) and wait for approval before writing code.
- Never install new third-party packages without justification and approval.
- Run commands (`manage.py`, tests, linters) inside the project's active environment (Docker container or virtualenv) rather than assuming host binaries.

## 2. Code Style & Maintainability
- Follow PEP 8, clear naming, and Python type hints on service functions and helpers.
- Keep views thin: parse/validate input, enforce permissions, delegate to `services.py` (writes) or `selectors.py` (reads), and return a response.
- Never create versioned duplicate files (`*2.py`, `*2.html`, `*_new.py`). Refactor or replace existing files cleanly.
- Prefer explicit, readable code over clever abstractions or hidden magic.

## 3. Database, ORM & Migrations
- Never create, edit, squash, or run migrations without explicit user approval.
- Prevent N+1 queries by default using `select_related`, `prefetch_related`, `only`/`defer`, and database-level aggregations.
- Wrap multi-step state mutations in `transaction.atomic()`. Use `select_for_update()` when mutating balances, stock, quotas, or other race-sensitive records.
- Avoid issuing database queries inside template loops or per-request middleware unless explicitly required and bounded.
- Avoid chaining business logic through Django `signals.py`; prefer explicit calls inside `services.py`.

## 4. Security & Resilience
- Scope every user-owned queryset to `request.user` (never fetch sensitive records with an unscoped `get_object_or_404(Model, pk=pk)`).
- Enforce authentication, object-level authorization, and Django CSRF protection on all state-changing routes.
- Never use `|safe` or `mark_safe` on untrusted or user-supplied data.
- Never hardcode secrets, API keys, or production credentials in settings or source files.
- Every outbound HTTP/API call must define explicit connect/read timeouts, structured error handling, and safe fallback behavior.

## 5. Testing & TDD Contract
- Follow Test-Driven Development (TDD) for new features and bug fixes: write failing tests first, implement minimal code to pass, then refactor.
- Cover four cases by default: happy path, unauthenticated access, unauthorized/forbidden access, and edge/idempotency cases.
- Before reporting a task complete, run the relevant test suite and linter and report the exact commands run and their results.

## 6. Async Tasks, Caching & Integrations
- Pass primary keys (not serialized model instances) to Celery or background workers, and make tasks idempotent with bounded retries.
- Isolate third-party integrations (payments, email, SMS, storage, webhooks) behind dedicated client/adapter modules so they can be mocked cleanly in tests.
- Treat cache as an optimization, never the source of truth; define explicit TTLs and invalidation points when caching querysets or fragments.
- Verify webhook signatures and payment amounts server-side against stored records before granting access or updating balances.

## 7. Models & Schema Design
- Define a custom user model (`AbstractUser` or `AbstractBaseUser`) at project start before initial migrations.
- Specify explicit `on_delete`, meaningful `related_name`, and `db_index` / `Meta.indexes` for fields used in filters, joins, and ordering.
- Enforce critical invariants at the database level using `UniqueConstraint` and `CheckConstraint`—not only in forms.
- For production databases, use expand-and-contract migrations for breaking changes (add nullable field → backfill → enforce constraint → drop old column).
