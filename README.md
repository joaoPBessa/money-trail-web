# money-trail-web

Frontend for [money-trail-api](https://github.com/joaoPBessa/money-trail-api) — a React + TypeScript single-page app.

## Tech stack

- [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/) — dev server and build
- [Vitest](https://vitest.dev/) + [React Testing Library](https://testing-library.com/react) — tests
- [oxlint](https://oxc.rs/docs/guide/usage/linter.html) — linting

## Prerequisites

- Node.js 24 (pinned in [`.nvmrc`](.nvmrc)). If you use [nvm](https://github.com/nvm-sh/nvm): `nvm use`.
- npm (bundled with Node).

## Setup

```powershell
npm install
npm run dev
```

The app is served at the URL printed in the terminal (defaults to `http://localhost:5173`).

## Scripts

| Script             | What it does                                   |
| ------------------ | ----------------------------------------------- |
| `npm run dev`       | Starts the Vite dev server with hot reload.     |
| `npm run build`     | Type-checks and builds the production bundle into `dist/`. |
| `npm run typecheck` | Type-checks the project without emitting output. |
| `npm run lint`      | Runs oxlint over the codebase.                  |
| `npm test`          | Runs the Vitest suite once.                     |
| `npm run preview`   | Serves the production build locally for a smoke check. |

## Project structure

```
src/
  features/     # one folder per feature; each owns its components, hooks, api calls and types
  components/   # shared, feature-agnostic UI components
  hooks/        # shared, feature-agnostic hooks
  lib/          # shared utilities (e.g. the API client, once added)
  types/        # shared TypeScript types
  assets/       # shared static assets (images, icons)
  test/         # test setup (e.g. src/test/setup.ts)
```

New feature work goes under `src/features/<feature-name>/`. Code only one feature uses stays inside that feature's folder; promote it to a shared folder only once a second feature needs it.

## Continuous integration & branch protection

Every pull request against `main` runs lint, typecheck, test and build via GitHub Actions (see [`.github/workflows/ci.yml`](.github/workflows/ci.yml)). `main` is protected: it cannot receive direct pushes, and a pull request can only be merged once all of those checks pass.
