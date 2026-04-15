# Getting Started

## Prerequisites

- Node.js 20+ (recommended)
- npm
- A running backend API

## Local Setup

1. Clone this repository.
2. Create a `.env.development` file in the project root with:

    `VITE_API_BASE_URL=<your backend base URL>`

3. Install dependencies:

    `npm install`

4. Start the development server:

    `npm run dev`

## Available Scripts

- `npm run dev` - Start local development server
- `npm run build` - Create production build
- `npm run lint` - Run ESLint
- `npm run test` - Run tests in watch mode
- `npm run test:run` - Run tests once (CI mode)
- `npm run test:ui` - Open Vitest UI

## Environment Notes

- The app requires `VITE_API_BASE_URL`.
- Startup fails fast if `VITE_API_BASE_URL` is missing.
- This repository is frontend-only and expects a separate backend API.

## Typical Dev Flow

1. Ensure backend is running and reachable from `VITE_API_BASE_URL`.
2. Run `npm run dev`.
3. Make changes and run:
   - `npm run lint`
   - `npm run test:run`
4. Validate production readiness with `npm run build`.