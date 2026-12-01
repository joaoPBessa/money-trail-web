# Frontend Scaffold Specification

**Approved**: 2026-11-30 - user: "Aprovar"

## Problem Statement

money-trail-web is the new React/TypeScript frontend for the money-trail-api. The repository currently has only a one-line README. There is no project scaffold, no CI, and no protection on `main`, so there is nowhere consistent for feature work to land and no automated gate on pull requests.

## Goals

- [x] A contributor can clone the repo and, from the README alone, install, run, test, lint and build the project.
- [x] Every pull request opened or updated against `main` automatically runs lint, typecheck, test and build.
- [x] `main` rejects direct pushes; changes land only through a pull request whose CI checks are green.

## Out of Scope

| Feature | Reason |
| --- | --- |
| API client / HTTP layer implementation | Scaffold provides the folder convention only, not the code |
| Routing and state-management library choice | Deferred to the first real feature |
| UI component library / design system | Deferred |
| Styling solution (CSS Modules, Tailwind, etc.) | Deferred to the first feature that needs styling |
| CD / deployment pipeline | Only CI for PRs was requested |
| Required reviewer approvals on `main` | Solo-maintainer project today (see Assumptions) |

---

## Assumptions & Open Questions

Decisions that are the user's call were asked directly (see confirmations below). The remaining items are tooling defaults that do not change product behavior and are safe to override later.

| Assumption / decision | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Package manager | npm | User's explicit choice | y - user: "npm (Recomendado)" |
| `src/` organization | Feature-based (`src/features/<name>/{components,hooks,api,types}`) | User's explicit choice | y - user: "Por feature (Recomendado)" |
| `main` protection strictness | Require PR + all CI checks green; no required reviewer approval | User's explicit choice (solo maintainer) | y - user: "PR + CI verde obrigatório" |
| Build tool | Vite (`react-ts` template) | Standard, fastest-starting modern tooling for a React+TS SPA; CRA is deprecated | n - tooling default, not product behavior |
| Test runner | Vitest + React Testing Library + jest-dom | Pairs natively with Vite, no extra config | n - tooling default |
| Linting | [oxlint](https://oxc.rs/) | create-vite's current `react-ts` template ships oxlint by default (Rust-based, zero extra config); adopted instead of the ESLint+Prettier combo assumed at spec time, since that's what the generator actually provides now | n - tooling default, corrected during implementation |
| Node version | 24, pinned via `.nvmrc` and `engines` in `package.json`, same version used in CI | Current LTS at implementation time (installed locally); corrected from the "20 LTS" assumed at spec time | n - tooling default, corrected during implementation |
| CI provider | GitHub Actions | Repo is hosted on GitHub (`joaoPBessa/money-trail-web`); no other CI requested | n - only sensible option |
| CI trigger | `pull_request` targeting `main` only (no push-to-main job, since `main` cannot receive direct pushes) | Matches the literal request ("CI para os novos PRs") | n - scoping default |

**Open questions:** none — all resolved or logged above.

---

## User Stories

### P1: Repository Scaffold & Guardrails ⭐ MVP

**User Story**: As the maintainer of money-trail-web, I want a scaffolded React/TypeScript project with automated CI and a protected `main` branch, so that future feature work starts from a consistent structure and nothing merges without passing checks.

**Why P1**: This is the entire ask — there is no smaller independently-valuable slice.

**Acceptance Criteria**:

1. The system SHALL provide a React + TypeScript project (Vite `react-ts` template) runnable via `npm install` and `npm run dev`. <!-- ubiquitous -->
2. The system SHALL provide a `src/` tree organized by feature (`src/features/`) plus shared `src/components/`, `src/hooks/`, `src/lib/`, `src/types/`, `src/assets/` folders, each tracked in git (via a placeholder file where empty). <!-- ubiquitous -->
3. The repository root SHALL contain a `README.md` describing: project purpose, tech stack, prerequisites (Node version), setup steps, the available npm scripts (`dev`, `build`, `lint`, `typecheck`, `test`), and the folder-structure convention. <!-- ubiquitous -->
4. WHEN a pull request is opened or updated against `main` THEN GitHub Actions SHALL run a workflow that installs dependencies and runs lint, typecheck, test and build steps. <!-- event-driven -->
5. IF any step of the CI workflow fails THEN the workflow SHALL report a failing status on the pull request's checks. <!-- unwanted-behavior -->
6. The `main` branch SHALL be protected by a GitHub branch protection rule that blocks direct pushes, including from the repo owner, and requires every change to go through a pull request. <!-- ubiquitous -->
7. WHILE the branch protection rule is active, a pull request targeting `main` SHALL be blocked from merging until the CI workflow's required checks all report success. <!-- state-driven -->
8. The system SHALL NOT require any reviewer approval to merge into `main`. <!-- ubiquitous, solo-maintainer default -->

**Independent Test**: Push a feature branch, open a PR against `main`, observe the CI workflow run (lint/typecheck/test/build) on the PR; confirm the merge button stays disabled until all checks pass; confirm `git push origin main` directly is rejected by GitHub with a protected-branch error.

---

## Edge Cases

- IF the CI workflow file itself is malformed THEN GitHub SHALL mark the run as failed/invalid, so the required status check never reports success and `main` stays protected (fails safe).
- IF a contributor runs `git push origin main` directly (including the repo owner) THEN GitHub SHALL reject the push due to the branch protection rule.

---

## Requirement Traceability

| Requirement ID | Story | Phase | Status |
| --- | --- | --- | --- |
| SCAF-01 | P1 | Execute | Verified |
| SCAF-02 | P1 | Execute | Verified |
| SCAF-03 | P1 | Execute | Verified |
| SCAF-04 | P1 | Execute | Verified |
| SCAF-05 | P1 | Execute | Verified |
| SCAF-06 | P1 | Execute | Verified |
| SCAF-07 | P1 | Execute | Verified |
| SCAF-08 | P1 | Execute | Verified |

**Coverage:** 8 total, 8 mapped to checks below, 0 unmapped. All 8 verified.

---

## Success Criteria

- [x] `npm install && npm run build` succeeds locally with exit code 0.
- [x] `npm run lint`, `npm run typecheck` and `npm test` all succeed locally with exit code 0.
- [x] A real pull request against `main` shows the CI workflow executing lint/typecheck/test/build. See [PR #1](https://github.com/joaoPBessa/money-trail-web/pull/1).
- [x] `gh api repos/joaoPBessa/money-trail-web/branches/main/protection` confirms PR-required (0 approvals), status-checks-required protection with `enforce_admins: true`.

---

## Checks

| # | Criterion | Check |
| --- | --- | --- |
| 1 | SCAF-01 — Vite React+TS app builds and runs | **Run build**: `npm run build` exits 0. Proof: run build \| exit code 0, `dist/` produced |
| 2 | SCAF-02 — feature-based folder convention exists | Manual inspection: `src/features/`, `src/components/`, `src/hooks/`, `src/lib/`, `src/types/`, `src/assets/` present and tracked in git |
| 3 | SCAF-03 — README covers required content | Manual inspection: README contains purpose, stack, prerequisites, setup, scripts table, folder convention |
| 4 | SCAF-04 — CI runs lint/typecheck/test/build on PR | Manual inspection of `.github/workflows/ci.yml` (`on: pull_request`, 4 steps) + a real test PR shows the workflow run |
| 5 | SCAF-05 — failing step fails the PR check | Same workflow run: a failing step marks the check red (verified by construction — any step uses `npm run <script>` with no `continue-on-error`) |
| 6 | SCAF-06 — `main` blocks direct pushes | `gh api repos/joaoPBessa/money-trail-web/branches/main/protection` shows the rule active; a direct `git push` to `main` is rejected |
| 7 | SCAF-07 — PR blocked from merging until CI green | Same `gh api` output shows `required_status_checks` naming the CI job(s); GitHub UI/API shows merge disabled while checks are pending/failing |
| 8 | SCAF-08 — no required reviewer approval | Same `gh api` output shows `required_pull_request_reviews.required_approving_review_count: 0` |

**Build**: `npm install && npm run build`

Verification note: this is infrastructure/config scaffolding with no application logic to subject to an adversarial test-quality review, so proofs are checked directly (commands run, `gh api` output inspected, a real test PR observed) rather than through the full sub-agent Verifier ceremony.

---

## Sources

- User request (this conversation): "frontend para a api money-trail-api... react/typescript... escopo inicial das pastas... primeira versão do readme... CI para os novos PRs... main protegida contra commits diretos"
