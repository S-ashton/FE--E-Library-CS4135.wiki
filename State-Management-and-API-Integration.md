# State Management and API Integration

## Redux Slices

- `auth` - login/logout, session restore, token refresh, account updates
- `books` - search/fetch/edit/delete/add-title/add-copy, copy availability
- `loans` - borrow, return, loan history, active loans
- `users` - fetch users, register users
- `recommendations` - personalised recommendation feed state

## API Client Design

`apiClient` (Axios) is configured with:

- `baseURL` from `VITE_API_BASE_URL`
- `withCredentials: true` for refresh cookie transport
- request interceptor adds `Authorization: Bearer <token>`
- response interceptor performs refresh-and-retry flow on qualifying `401`s

## Key API Areas Used

- Auth: `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/register`
- User profile/settings: `/users/me`, `/users/me/email`, `/users/me/password`, `/users`
- Books: `/books/search`, `/books/:id`, `/books/addTitle`, `/books/addCopy`, `/books/changeStatus`, `/books/countCopies`
- Loans: `/loans`, `/loans/history`, `/loans/active`, `/loans/:id/return`
- Recommendations: `/recommendations`

## Data Flow Pattern

Typical flow in this app:

1. Page/component calls a custom hook
2. Hook dispatches async thunk
3. Thunk calls `apiClient`
4. Slice updates loading/error/data state
5. UI reads state and renders feedback (loading, error, success)