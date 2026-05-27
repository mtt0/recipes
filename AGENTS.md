# AGENTS.md

## Cursor Cloud specific instructions

### Services

| Service | Command | Port |
|---------|---------|------|
| Next.js dev server | `pnpm dev` | 3000 |

This is a fully static Next.js 15 site (SSG). No database, Docker, or external services required at runtime.

### Key commands

Refer to `CLAUDE.md` for the full command reference. Summary:

- **Lint:** `pnpm lint`
- **Validate YAMLs:** `node scripts/build-recipes-api.mjs` (de-facto test suite)
- **Dev server:** `pnpm dev` (leave running; do not kill/restart during tasks)
- **Full build:** `pnpm build` (requires network for HF avatar/date fetches)

### Non-obvious caveats

- The project ships without a committed `eslint.config.mjs`. One must exist for `pnpm lint` to work non-interactively. If missing, create a standard Next.js flat config using `@eslint/eslintrc` FlatCompat + `next/core-web-vitals`.
- `pnpm install` warns about ignored build scripts for `sharp` and `unrs-resolver`. These are non-blocking — Next.js falls back to built-in image optimization and ESLint resolves without native bindings.
- The `build-recipes-api.mjs` script emits a `MODULE_TYPELESS_PACKAGE_JSON` warning because `package.json` lacks `"type": "module"`. This is cosmetic and does not affect correctness.
- Commit convention: always use `git commit -s` (DCO sign-off required by CI).
- `public/` contents are generated — never commit them.
