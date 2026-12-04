# Dependency review — 2026-12-04

Updated the npm lockfile within existing manifest ranges. No direct major upgrades or application changes.

## Inventory and policy

Root package.json and package-lock.json (v3) define the app and tooling graph. Direct dependencies use caret ranges, except TypeScript (~5.9.3, patches only); the lockfile pins reproducible installs. No additional package manifests, Deno lockfile, or automated dependency-update configuration were found. skills-lock.json tracks agent skills.

Supabase Edge Functions separately import npm:stripe@22, npm:@supabase/supabase-js@2, and npm:jose@5. These floating imports remain unchanged and are outside this npm audit. Pinning and deployment validation need a separate change.

## Security and release review

Registry npm audit went from eight affected packages (one critical, seven moderate) to zero. These are dependency-chain counts, not distinct exploitable vulnerabilities. cross-spawn 7.0.6 → 7.1.2 addresses Windows injection advisories [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) and [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh).

The TypeScript ESLint family was updated together to 8.74.0. Its upstream dependency change upgrades transitive minimatch 10.2.6 → 11.0.10, clearing amplification and escape findings. This is the only existing transitive major bump. Reviewed [minimatch's changelog](https://github.com/isaacs/minimatch/blob/main/changelog.md): v11 replaces regex matchers, removes makeRe/AST and related APIs, and adjusts glob behavior. The parent selects this version without an override; unchanged lint results validate the repository's use. Reviewed [TypeScript ESLint notes](https://github.com/typescript-eslint/typescript-eslint/blob/main/CHANGELOG.md) and [Vite 6.4.6 notes](https://github.com/vitejs/vite/blob/v6.4.6/packages/vite/CHANGELOG.md); Vite fixes virtual-module ID escaping. Browser-based release lookup failed; raw upstream changelogs were retrieved successfully.

## Deferred work

- Major migrations excluded: ESLint/@eslint/js 10, jest-dom 8, Node types 26, plugin-react 6, Vitest/coverage 5, globals 17, jsdom 31, Tailwind 4, TypeScript 7, Vite 8. Review migration notes and validate each separately before adoption.
- react-refresh 0.5 is outside its compatible range. React Hooks 7.1.1 remains deferred because the prior review documented new lint errors; retain 7.0.1.
- Clerk still reports its package as unsupported; migrate to @clerk/react separately with auth validation. ESLint 9 also emits an unsupported-version notice.
- Live authentication, Supabase services, Windows behavior, and Edge Function deployment were not tested.

## Verification

Node 26.12.1 / npm 11.20.0. Clean npm ci succeeds. All 20 test files / 112 tests pass with local placeholder Supabase URL/key. Production build passes. Lint passes both before and after. npm audit reports zero findings. Tests emit Node's localStorage experimental warning.

## Direct locked versions

Manifest requirements are unchanged; associated Supabase packages were upgraded together. Remaining transitive patch/minor changes are recorded in package-lock.json.

| Package | Before | After |
| --- | --- | --- |
| @clerk/clerk-react | 5.61.11 | 5.61.12 |
| @supabase/supabase-js | 2.119.0 | 2.120.0 |
| react-router-dom | 7.18.5 | 7.18.7 |
| @testing-library/user-event | 14.6.8 | 14.6.14 |
| @types/node | 24.19.2 | 24.19.4 |
| @types/react | 19.3.0 | 19.3.3 |
| autoprefixer | 10.6.2 | 10.7.1 |
| postcss | 8.5.32 | 8.5.34 |
| typescript-eslint | 8.72.1 | 8.74.0 |
| vite | 6.4.5 | 6.4.6 |