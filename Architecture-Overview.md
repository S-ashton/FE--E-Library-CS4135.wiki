
---

## `Architecture-Overview.md`

```md
# Architecture Overview

## High-Level Structure

Main application code lives under:

- `src/app/pages` - route-level pages
- `src/app/components` - shared UI and layout components
- `src/app/store` - Redux slices + global store
- `src/app/hooks` - feature hooks and data orchestration
- `src/app/services` - API client setup
- `src/app/router` - routing and access guards
- `src/app/utils` - pure helpers and validators
- `src/app/types` - DTO/domain typing

## App Boot Sequence

1. `main.tsx` creates the React app
2. Redux `Provider` is attached
3. `injectStore(store)` connects Axios interceptors to Redux
4. `ToastProvider` wraps the app for user notifications
5. `App.tsx` dispatches `restoreSession()` on startup
6. App renders routes after session restore completes

## Authentication Model

- Access token stored in Redux (`auth.token`)
- Refresh token handled as HttpOnly cookie (backend-managed)
- Axios response interceptor handles `401` and triggers `/auth/refresh`
- Failed refresh clears auth state and redirects to login via route guards