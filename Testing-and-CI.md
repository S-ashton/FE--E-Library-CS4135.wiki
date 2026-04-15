# Testing and CI

## Testing Stack

- Vitest
- Testing Library (`@testing-library/react`)
- Jest DOM matchers (`@testing-library/jest-dom`)
- jsdom test environment

## Running Tests Locally

- Watch mode:

  `npm run test`

- Single run (recommended before push/PR):

  `npm run test:run`

- Interactive UI:

  `npm run test:ui`

## Test Configuration

- Vitest config: `vite.config.ts`
- Setup file: `src/test/setup.ts`
- Environment: `jsdom`
- Globals enabled: `true`

## What the Setup File Does

`src/test/setup.ts` currently:

- imports Jest DOM matchers
- defines shared mocks used across component tests

## CI Workflow

Workflow name: **Frontend CI**  
Workflow file: `.github/workflows/frontend-ci.yml`

### Triggers

- Push to: `main`, `develop`
- Pull requests targeting: `main`, `develop`

### Pipeline Steps

1. Check out repository
2. Set up Node 20 with npm cache
3. Install dependencies with `npm ci`
4. Run tests with `npm run test:run`
5. Build app with `npm run build`

## CI Expectations for Pull Requests

A PR is considered healthy when all CI checks pass, especially:

- test suite is green
- production build succeeds
- no lint issues in local validation (recommended before pushing)

## Recommended Pre-PR Local Checklist

- `npm ci` (or `npm install` for local dev)
- `npm run lint`
- `npm run test:run`
- `npm run build`