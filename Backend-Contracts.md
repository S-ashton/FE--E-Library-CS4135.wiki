# Backend Contract

This document describes the API contract expected by the frontend in this repository.  
It is a consumer-side contract (frontend expectations), so backend behavior should match this unless intentionally revised.

## Base URL and Transport

- Base URL is provided by env var: `VITE_API_BASE_URL`
- All requests are sent via Axios with `withCredentials: true`
- Refresh/session flows assume HttpOnly cookie support (for refresh token)

## Authentication Model

- Access token is returned in response bodies (login/refresh) and sent as:
  - `Authorization: Bearer <token>`
- Refresh token is expected to be stored in an HttpOnly cookie and sent automatically by the browser
- On `401` (except login/refresh requests), frontend attempts automatic token refresh (`POST /auth/refresh`)
- If refresh fails, frontend clears auth state and treats session as expired

---

## Shared Data Shapes

### UserRole

`"USER" | "STAFF" | "ADMIN"`

### AuthUser (from `GET /users/me`)

- `id: string`
- `email: string`
- `role: UserRole`

### BookDTO

- `id: number`
- `title: string`
- `author: string`
- `description?: string`
- `yearPublished: number`
- `genre: string`
- `coverImageUrl: string | null`
- `language: string`
- `copiesAvailable?: number`
- `totalCopies?: number`

### BookCopyDTO

- `id: number`
- `bookId: number`
- `status: string`

### LoanDTO

- `id: string`
- `userId?: number`
- `userEmail?: string`
- `bookTitle?: string`
- `bookId: string | number`
- `borrowDate?: string`
- `dueDate: string`
- `returnDate?: string | null`
- `status: string`
- `fineAmount: number`

### RecommendationResponse

- `bookId: number`
- `score: number`

---

## Auth Endpoints

## `POST /auth/login`

Request body:

- `email: string`
- `password: string`

Response body:

- `token: string`
- `expiresAt: ISO datetime string`

Also expected:

- sets refresh token cookie (HttpOnly)

---

## `POST /auth/refresh`

Request body:

- none

Response body:

- `token: string`
- `expiresAt: ISO datetime string`

---

## `POST /auth/logout`

Request body:

- none

Response:

- any `2xx` status accepted by frontend

---

## `POST /auth/register`

Used for self-registration (`USER`) and admin-created users.

Request body:

- `email: string`
- `password: string`
- `role: "USER" | "STAFF" | "ADMIN"`

Response:

- created user object (frontend currently pushes this into users state/list)

Supported error body variants:

- `{ "message": "Human-readable error" }`
- `{ "errors": [{ "message": "Validation message" }] }`

---

## User Endpoints

## `GET /users/me`

Auth:

- bearer token required

Response body:

- `id: string`
- `email: string`
- `role: UserRole`

---

## `PUT /users/me/email`

Request body:

- `email: string`

Response body:

- `id: string`
- `email: string`
- `role: UserRole`

---

## `PUT /users/me/password`

Request body:

- `currentPassword: string`
- `newPassword: string`

Response:

- any success `2xx` (body optional)

---

## `GET /users`

Purpose:

- staff/admin user list

Response body (array):

- `id: number`
- `email: string`
- `role: UserRole`
- `createdAt: ISO datetime string`

---

## Book Endpoints

## `GET /books/search`

Query params (all optional):

- `keyword: string`
- `genre: string` (frontend sends uppercase)
- `year: number`
- `language: string` (frontend sends uppercase)

Response body:

- preferred: `BookDTO[]`
- frontend also tolerates a single object and normalizes it to array

Notes on compatibility:

- frontend also attempts to normalize alternate key names:
  - `copies_available` or `availableCopies` -> `copiesAvailable`
  - `total_copies` or `copyCount` or `numberOfCopies` -> `totalCopies`

---

## `GET /books/:bookId`

Response body:

- `BookDTO`

---

## `POST /books/addTitle`

Content type:

- `multipart/form-data`

Form fields sent by frontend:

- `title` (string)
- `author` (string)
- `description` (string)
- `yearPublished` (string/number)
- `genre` (string)
- `language` (string, defaults to `"ENGLISH"` if not set)
- `coverImage` (file, optional)

Response body:

- created `BookDTO` (or compatible object)

---

## `PUT /books/:bookId`

Content type:

- `multipart/form-data`

Form fields:

- same as `POST /books/addTitle`

Response body:

- updated `BookDTO` (or compatible object)

---

## `DELETE /books/:bookId`

Response:

- success `2xx`; body not required by frontend

---

## `GET /books/countCopies`

Query params:

- `bookId: number` (required)
- `status: string` (optional, e.g. `AVAILABLE`)

Response body:

- number (count)

Frontend behavior note:

- in some flows, if backend returns `409`, frontend interprets this as no available copies

---

## `GET /books/getAvailableCopy`

Query params:

- `bookId: number`

Response body:

- `BookCopyDTO`

---

## `POST /books/addCopy`

Query params:

- `titleId: number`

Headers sent by frontend:

- `X-Authenticated-User-Id: <user-id>`

Response body:

- expected: `BookCopyDTO`
- tolerated alternative: object containing at least `status` and `bookId`

---

## `PUT /books/changeStatus`

Query params:

- `copyId: number`
- `status: "AVAILABLE" | "ON_LOAN" | "UNAVAILABLE"`

Headers sent by frontend:

- `X-Authenticated-User-Id: <user-id>`

Response body:

- `BookCopyDTO`

---

## `POST /books/titlesByIds/:ids`

Current frontend call form:

- `POST /books/titlesByIds/${bookIds}` where `bookIds` is serialized in path (commonly comma-separated)

Response body:

- backend-defined title payload (frontend currently treats this loosely)

---

## Loan Endpoints

## `POST /loans`

Purpose:

- borrow a book/copy

Request body sent by frontend:

- always includes `bookId: string`
- may also include `email: string` if available in auth state

Response body:

- `LoanDTO`

Important integration note:

- frontend currently treats `loan.bookId` as a copy identifier in some local mapping flows

---

## `GET /loans/history`

Response body:

- `LoanDTO[]` for current user history

---

## `GET /loans/active`

Response body:

- `LoanDTO[]` for global active/overdue loans view (staff/admin pages)

---

## `POST /loans/:loanId/return`

Response body:

- updated `LoanDTO` for the returned loan

---

## Recommendation Endpoints

## `GET /recommendations`

Query params:

- `limit?: number`

Response body:

- array of recommendation items:
  - `bookId: number`
  - `score: number`

---

## Error Contract Recommendation

Frontend can handle several variants, but this is the safest standard:

- `{ "message": "Human-readable error message" }`

Optional validation format:

- `{ "errors": [{ "field": "email", "message": "Email already exists." }] }`

## Status Codes Used by Frontend Logic

- `200/201/204`: success
- `400/422`: validation/user input errors
- `401`: unauthorized (can trigger refresh flow)
- `403`: forbidden/role restrictions
- `409`: conflict (used by frontend in copy-availability edge handling)
- `5xx`: generic server failure fallback paths