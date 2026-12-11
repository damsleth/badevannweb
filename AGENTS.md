# badevannweb

Web frontend for Norwegian bathing-water temperatures. npm workspace, Node 20+ (CI runs 22):

- `api/`: Express + TypeScript, wraps the `badevann` package. Imports `badevann/src/...` (private API), so a `badevann` major bump can break it. Own 15-minute memory cache with stale fallback.
- `web/`: Vite + TypeScript SPA, one vanilla custom element (`badevann-app`).

## Commands (repo root)

```bash
npm run dev       # API :3000 + web :5173
npm run lint      # tsc --noEmit, both workspaces
npm test          # vitest, both workspaces
npm run build
npm run test:e2e  # Playwright; first run: npm exec --workspace web playwright install chromium
```

CI (`.github/workflows/ci.yml`) runs lint, test and build; not e2e.

## Ground rules

- Work lands on `dev`; `main` (the default branch) is fast-forwarded to `dev`, no merge commits.
- Env vars: `API_PORT`, `API_HOST`, `CORS_ORIGIN`, `API_CACHE_TTL_MS`, `WEB_DIST` (API serves the built web from that path). Template: `.env.example`.
- `package-lock.json` keeps every platform's optional deps so Linux builds work; regenerate it the same way, not from a macOS-only install.
- Public repo: fake data only in tests and fixtures.
- UX loop: `uxl` config in `web/uxl.config.mjs` (`npm run uxl:* --workspace web`).
