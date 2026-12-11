# GH Mobile+

An unofficial, free, open-source GitHub client for mobile browsers, delivered as a Progressive Web App (PWA).

> GH Mobile+ is not affiliated with or endorsed by GitHub, Inc.

[日本語版 README (README.ja.md)](./README.ja.md)

## Overview

GH Mobile+ lets you triage notifications, review pull-request diffs, inspect Actions runs, and edit files from your phone. It installs directly from the browser and keeps session state and offline caches on your device, with zero server-side storage or analytics.

## Features

- **Home & Work:** Contribution calendar, actionable Work-queue counters (review requests, your open PRs, assigned issues/PRs, failing CI), recently pushed repositories, and a separate Following feed for activity and releases.
- **Notifications:** Thread view, single-tap or swipe triage with deferred Undo, and bulk actions.
- **Code Review:** Viewed-file tracking, hunk navigation, single-line and multi-line comments, change suggestions, and full review submission.
- **Pull Requests & Issues:** Timelines, Markdown composer with preview and autocomplete, labels, assignees, branch comparison, PR/draft creation, and merge controls.
- **Code Browser & Editor:** Web Worker syntax highlighting (Shiki) and text file creation/editing (CodeMirror 6) via direct commit, branch + PR, or fork + PR.
- **GitHub Actions:** Workflow runs, jobs, step logs, re-run, cancel, and `workflow_dispatch` with typed inputs.
- **Repositories & Profile:** Personal repository creation, configurable forks, repository settings for administrators, profile and social-link editing (on-demand `user` scope consent), and scoped GitHub search.
- **Mobile Shell:** Multi-account switching (up to 5 accounts), interactive edge-swipe navigation, optional biometric/device app lock, offline reading of cached views, and full English/Japanese localization.

## Requirements & Installation

- **Supported browsers:** Safari on iOS / iPadOS 18.4+, or current Chrome on Android.
- **Public preview:** [gh-mobile-plus.pages.dev](https://gh-mobile-plus.pages.dev) (desktop Chrome sign-in, Inbox, and public Actions logs verified; installed hardware checks in [`docs/TESTING.md`](./docs/TESTING.md) pending).
  - **iPhone / iPad:** Open in Safari → Share → **Add to Home Screen**, then sign in inside the installed app (its session is isolated from Safari tabs).
  - **Android:** Open in Chrome → tap **Install app** (or Chrome menu → **Add to Home screen**).
  - **Browser tab:** Select **Continue in browser** during onboarding.

## Architecture

The React 19 SPA calls GitHub's REST and GraphQL APIs directly from the browser. Stateless Cloudflare Pages Functions under `/auth/*` perform only OAuth PKCE code exchange and single-use refresh-token rotation (required because GitHub's token endpoint blocks browser CORS requests).

Access tokens live strictly in memory; refresh tokens live in encrypted `HttpOnly` `SameSite=Strict` cookies (`AES-GCM` with rotatable `kid` keys). Per-account offline caches live in IndexedDB. See [`docs/SPEC.md`](./docs/SPEC.md) and [`docs/adr/`](./docs/adr/) for full specifications and architectural decisions.

## Self-Hosting

GH Mobile+ runs on the Cloudflare Pages free tier:

1. Create a GitHub **OAuth App** with callback URL `https://<your-project>.pages.dev/auth/callback` and **expiring user tokens** enabled.
2. Create a Cloudflare Pages **Direct Upload** project (`main` production branch) and set `name` in `wrangler.toml`.
3. Configure Pages variables and secrets ([`docs/SPEC.md §14`](./docs/SPEC.md#14-configuration)):
   - **Variables:** `GHM_GITHUB_CLIENT_ID`, `GHM_TOKEN_MODE` (`expiring`), `GHM_COOKIE_ACTIVE_KID` (e.g. `k1`).
   - **Secrets:** `GHM_GITHUB_CLIENT_SECRET`, `GHM_COOKIE_KEYS` (`{"k1":"<key>"}` generated via `openssl rand -base64 32`).
   - Never set `GHM_DEV_INSECURE_COOKIES`, `GHM_GITHUB_OAUTH_ORIGIN`, or `GHM_GITHUB_API_ORIGIN` in production.
   - Optional build variable: `VITE_GHM_SOURCE_URL` (repository link shown in About).
4. For automated GitHub Actions deployment on `main`, set repository variable `CLOUDFLARE_ACCOUNT_ID` and Actions secret `CLOUDFLARE_API_TOKEN` (Cloudflare Pages Edit permission). For manual deployment:

```sh
pnpm build
pnpm exec wrangler pages deploy dist --branch main
```

To rotate cookie keys without signing users out, add a new `kid` entry to `GHM_COOKIE_KEYS`, update `GHM_COOKIE_ACTIVE_KID`, and remove the old key after its maximum refresh window (up to 6 months).

## Development

Requires Node.js LTS and `pnpm`. Create a dedicated local GitHub OAuth App with callback URL `http://localhost:8788/auth/callback`.

```sh
pnpm install --frozen-lockfile
cp .dev.vars.example .dev.vars   # populate local OAuth App credentials
pnpm dev
```

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start SPA and `/auth/*` Pages Functions at `http://localhost:8788` |
| `pnpm typecheck` | Run TypeScript strict typecheck |
| `pnpm lint` | Run ESLint with zero warnings |
| `pnpm format:check` / `pnpm format` | Check or apply Prettier formatting |
| `pnpm i18n:check` | Verify `en` / `ja` message catalog parity |
| `pnpm test` | Run unit and Cloudflare Worker tests (Vitest) |
| `pnpm e2e` | Run Playwright E2E suite (WebKit iPhone 15, Chromium Pixel 8 & desktop) |
| `pnpm build && pnpm size` | Build production bundle and enforce gzipped size budget |
| `pnpm ci:all` | Execute the complete CI verification suite |
| `pnpm gql:generate` | Regenerate GraphQL types from `schema/github.graphql` |
| `pnpm icons` / `pnpm run licenses` | Regenerate PWA icons / third-party license manifest |

Before the first E2E run, install browsers with `pnpm exec playwright install webkit chromium`. E2E tests serve the production build over HTTPS on port `8788` against a local mock GitHub server on port `8790` without reading `.dev.vars`. In `pnpm dev`, `/__diagnostics` runs the live spike probes defined in `docs/SPEC.md §12`.

## Contributing & Security

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for contribution guidelines and [`SECURITY.md`](./SECURITY.md) for private vulnerability reporting.

## License

[MIT](./LICENSE)
