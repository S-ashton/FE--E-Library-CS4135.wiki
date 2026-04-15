# Routing and Access Control

## Public Routes

- `/login`
- `/unauthorised`

These are wrapped with `PublicLayout` (no main app nav layout).

## Protected Routes

Accessible only when authenticated (`ProtectedRoute`):

- `/` (redirects by role)
- `/catalogue`
- `/settings`

## Role-Restricted Routes

### USER

- `/dashboard`

### STAFF + ADMIN

- `/manage`
- `/loans`

### ADMIN only

- `/admin`

## Root Redirect Rules

`/` redirects to:

- `ADMIN` -> `/admin`
- `STAFF` -> `/manage`
- default/authenticated user -> `/dashboard`

## Not Found

- `*` -> `NotFound` page