# Spec: Registration

## Overview
This step implements real user registration for Spendly. Currently `/register` only renders the signup template on GET — there is no POST handler, no validation, and no database insert. This feature wires the existing `register.html` form up to the `users` table so new visitors can actually create an account, with proper validation, duplicate-email checking, and password hashing. It is the first feature built on top of the database layer from Step 1, and it unblocks future steps (login, profile, expenses) that require real user accounts to exist.

## Depends on
- Step 1 (Database Setup) — `database/db.py` must provide a working `get_db()` and the `users` table. This is already complete.

## Routes
- `POST /register` — accepts the signup form (`name`, `email`, `password`, `confirm_password`), validates input, hashes the password, inserts a new user, and redirects to `/login` on success — public
- `GET /register` — already implemented (renders the form) — unchanged — public

No other new routes. Login/session handling (actually authenticating and starting a session) is out of scope for this step and belongs to a future login step.

## Database changes
No database changes. The existing `users` table in `database/db.py` (`id`, `name`, `email`, `password_hash`, `created_at`) already supports registration as-is.

## Templates
- **Create:** none
- **Modify:** `templates/register.html` — add an `{% if error %}` block is already present; ensure field values are repopulated on validation failure (e.g. keep `name`/`email` filled in via `value="{{ name or '' }}"`) so the user doesn't have to retype everything after an error; add a new **Confirm password** field directly below the existing password field

## Files to change
- `app.py` — replace the `/register` GET-only stub with a route that accepts `GET` and `POST`; on `POST`, validate input (including that `password` matches `confirm_password`), check for duplicate email, hash the password, insert the user, and redirect to `/login`; on validation failure, re-render `register.html` with an `error` message (and the submitted `name`/`email` to repopulate the form)
- `templates/register.html` — add a `confirm_password` input field; repopulate `name` and `email` field values after a failed submission

## Files to create
None.

## New dependencies
No new dependencies.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug (`generate_password_hash`)
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Validate on the server even though the form has HTML5 `required`/`type` attributes (never trust client-side validation alone):
  - `name`, `email`, `password`, `confirm_password` must all be non-empty after stripping whitespace (name/email only — see note below)
  - `email` must contain `@`
  - `password` must be at least 3 characters
  - `password` must exactly match `confirm_password` — show "Passwords do not match." on mismatch
  - `email` must not already exist in the `users` table (case-insensitive comparison) — show "An account with this email already exists." on collision
- On any validation failure, return the same `register.html` template with a specific `error` message and HTTP 200 (no redirect) — do not lose the user's `name`/`email` input
- On success, insert the user then redirect (HTTP 302) to `/login` — do not start a session or log the user in automatically (no session/auth mechanism exists yet)

## Definition of done
- [ ] Submitting the form with valid name, email, and password (≥3 chars) where `confirm_password` matches creates a new row in `users` with a hashed password and redirects to `/login`
- [ ] Submitting with an email that already exists in `users` re-renders `register.html` with an "already exists" error and does not insert a duplicate row
- [ ] Submitting with a password shorter than 3 characters re-renders `register.html` with a validation error and does not insert a row
- [ ] Submitting with `password` and `confirm_password` that don't match re-renders `register.html` with "Passwords do not match." and does not insert a row
- [ ] Submitting with an empty name, email, or password re-renders `register.html` with a validation error and does not insert a row
- [ ] After a failed submission, the previously entered name and email are still visible in the form fields
- [ ] The stored password is a werkzeug hash, never the plaintext password (verify by inspecting the `users` table)
- [ ] `GET /register` still renders the empty form as before
- [ ] App starts and runs without errors (`python app.py`)
