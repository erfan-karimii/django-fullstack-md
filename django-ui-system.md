---
trigger: glob
globs: "**/*.html, **/*.css, **/*.js, **/templates/**/*"
description: General Django Templates, Tailwind CSS, jQuery, AJAX, accessibility, and frontend performance standards.
---
# General Django UI & Template Standards

## 1. Template Inheritance & Structure
- Use a single primary layout shell (`base.html`) with predictable `{% block %}` slots (title, styles, content, modals/toasts, scripts).
- Keep templates declarative and free of complex business logic or database queries. Move formatting and computation to selectors, model properties, or template tags.
- Extract repeating UI elements into focused partials under `templates/components/` or `templates/partials/` (e.g., `_form_field.html`, `_pagination.html`, `_modal.html`, `_empty_state.html`, `_toast.html`).

## 2. Tailwind CSS & Styling Consistency
- Use **Tailwind CSS** as the sole styling system. Never introduce a second CSS framework (such as Bootstrap) or scatter inline `style=""` attributes.
- Follow the project's existing Tailwind theme tokens (colors, typography, spacing, dark-mode classes).
- Prefer Django template partials over heavy custom CSS or overusing `@apply` when reusing complex component styles.
- **Tailwind class scanning safety:** Always write complete, static class names in templates and JS (never construct class names dynamically like `` `bg-${color}-500` ``), so Tailwind's compiler includes them in the build. - Build mobile-first (`sm:`, `md:`, `lg:`) and implement all core UI states on every view: default/populated, empty state, validation error state, and loading/disabled state.  ## 3. jQuery & AJAX Interactivity - **Stack constraint:** Use **jQuery + AJAX (`$.ajax`)** for dynamic interactions. Do **not** use HTMX.
- **Global CSRF setup:** Configure Django's CSRF token once in a shared base JS file via `$.ajaxSetup` (attaching the `X-CSRFToken` header from the `csrftoken` cookie on `POST`, `PUT`, `PATCH`, and `DELETE` requests) instead of repeating token logic per call. - **Script organization:** Place reusable scripts in `static/js/` rather than writing large inline `<script>` blocks inside HTML templates. Wrap initialization in `$(function () { ... })` and use delegated event listeners (e.g., `$(document).on("click", ".js-action", ...)`) for elements added or replaced via AJAX. - **AJAX lifecycle & resilience:** Every `$.ajax` call must handle:
  - `beforeSend`: disable the trigger button / show a loading indicator to prevent double submissions.
  - `success`: update the targeted DOM node or render server feedback cleanly.
  - `error`: display clear inline field errors (for 400/422) or a user-friendly toast/alert (for 403/500/network failures).
  - `complete`: always restore button/loading states.
- **Response contracts:** Return clean JSON payloads or minimal HTML fragment partials from AJAX endpoints—never return a full `base.html` document for an AJAX partial swap.
- **XSS prevention:** Always use `.text()` (never `.html()`) when inserting untrusted or user-generated strings into the DOM.

## 4. Accessibility & Frontend Performance
- Use semantic HTML (`<main>`, `<nav>`, `<header>`, `<section>`, `<button type="button">` for JS/AJAX actions, `<a href="...">` for navigation).
- Pair every form control with a visible `<label for="...">` and accessible error feedback; never rely on placeholders alone.
- Lazy-load below-the-fold images (`loading="lazy"`) and define explicit dimensions or Tailwind aspect utilities (`aspect-*`) to prevent layout shift (CLS).
- Load jQuery and page scripts in the `base.html` script block at the bottom of `<body>` (or with `defer`) to avoid render-blocking.
