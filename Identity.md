Nov 16, 2026 · @BraceroInSabot

# Module: identity

**Stories:** US-01 (staff accounts, sessions, permissions), US-24 (staff language).
**Status:** skeleton only. US-01 is not implemented yet.

## What exists now

* `StaffUser` (Django model, `infrastructure/models.py`) set as `AUTH_USER_MODEL`. It had to exist
  before the first migration, because changing the user model later means resetting migrations.
* Fields: `id` (UUID v4), `email` (login), `password` (Argon2), `is_active`, `is_staff`
  (Django admin only), `is_superuser`, `date_joined`.
* The email is stored trimmed and lower-cased, and a database constraint on `LOWER(email)` keeps it
  unique without regard to case (US-01: unique, case-insensitive email). Login lookups use
  `email__iexact`.
* **Difference from the US-01 diagram (reported, owner decision 2026-11-05):** the diagram types
  `STAFF_USER.email` as `citext`. The implementation keeps a plain `varchar` and enforces case-insensitive
  uniqueness with the lower-casing above plus a unique index on `LOWER(email)`. Same rule, no PostgreSQL
  extension; Django 5.2 no longer ships a citext email field.
* `createsuperuser` creates a technical Django admin account. It is **not** the first General Manager,
  which the US-01 seed creates from `INITIAL_GM_EMAIL` and `INITIAL_GM_TEMPORARY_PASSWORD`.

## Added by US-01 / US-24

Role, property scope, permission matrix, account lockout, must-change-password, password reset,
login/logout/me endpoints, absolute 12-hour session check, staff language.

## Endpoints, events, jobs

None yet.

## How to test manually

`make migrate`, then `make superuser` and sign in at http://localhost/admin/.
