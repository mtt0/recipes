# AGENTS.md

## Cursor Cloud specific instructions

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Next.js dev server | `pnpm dev` | 3000 | HMR enabled; do NOT kill or restart during tasks (per CLAUDE.md) |

### Lint / Validate / Build

- **Lint**: `pnpm lint` — runs `next lint`. Pre-existing lint warnings/errors exist in the codebase; exit code 1 from those is expected.
- **YAML validation**: `node scripts/build-recipes-api.mjs` — fastest feedback loop for recipe YAML edits. Must print `✓ JSON API: N models, 8 strategies`.
- **Full build**: `pnpm build` — rebuilds JSON API, fetches HF logos/dates, then runs `next build`. Not needed during iterative development.

### Non-obvious caveats

- The project requires a `.eslintrc.json` file for `pnpm lint` to run non-interactively. If missing, create it with `{"extends":"next/core-web-vitals"}`.
- `pnpm install` will warn about ignored build scripts for `sharp` and `unrs-resolver`. This is benign for development — Next.js uses a JS fallback for image optimization in dev mode.
- The `public/` directory is generated at build time and gitignored. Run `node scripts/build-recipes-api.mjs` to regenerate the JSON API files needed by the dev server.
- Commits must include `Signed-off-by` trailer: always use `git commit -s`.
- There is no test suite. The build-recipes-api script is the de-facto validator.
