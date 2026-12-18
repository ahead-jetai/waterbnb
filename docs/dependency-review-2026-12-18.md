# Dependency review — 2026-12-18

Applied a security-focused lockfile update within existing manifest ranges. npm audit decreased from 9 affected packages (2 critical, 7 moderate) to zero. These counts include dependency chains and do not establish application exploitability.

## Inventory and policy

The root package.json and package-lock.json define npm dependencies. Direct dependencies use caret ranges except TypeScript (~5.9.3); ranges remain unchanged. No dedicated automated update configuration was found. skills-lock.json tracks agent skills.

Supabase Edge Functions use floating npm:stripe@22, npm:@supabase/supabase-js@2 and npm:jose@5 imports without a checked-in Deno lockfile. These were not changed or covered by npm audit. Pinning and deployment validation remain separate follow-up work.

## Changes and release review

| Package/group | Before | After | Reason |
| --- | --- | --- | --- |
| Vite | 6.4.5 | 6.4.6 | Development-server code-execution advisory |
| TypeScript ESLint family | 8.72.1 | 8.76.0 | Compatible upstream dependency remediation |
| cross-spawn | 7.0.6 | 7.1.2 | Windows command/argument injection fixes |
| Nested minimatch | 10.2.6 | 11.0.18 | Amplification and escaping advisories |

Related transitive changes update ignore and brace-expansion and introduce @isaacs/nonrecursive-glob-match. No direct major upgrades or overrides were applied.

Reviewed [Vite's changelog](https://github.com/vitejs/vite/blob/v6.4.6/packages/vite/CHANGELOG.md): 6.4.6 escapes virtual-module IDs. The audit identifies [the Vite advisory](https://github.com/advisories/GHSA-p4f5-76q4-ffq7), [cross-spawn command injection](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), [argument injection](https://github.com/advisories/GHSA-m6qr-m48x-3xhh), and [non-plain command injection](https://github.com/advisories/GHSA-w3gc-668g-rf8f).

The transitive minimatch major was evaluated separately after resolution. Its [changelog](https://github.com/isaacs/minimatch/blob/main/changelog.md) removes makeRe/AST APIs and changes path matching. This is upstream-selected by TypeScript ESLint, not a forced override. The [TypeScript ESLint changelog](https://github.com/typescript-eslint/typescript-eslint/blob/main/packages/typescript-estree/CHANGELOG.md) was reviewed; the installed lint behavior remains identical. This resolves the [amplification](https://github.com/advisories/GHSA-g3hv-75wg-m249) and [escaping](https://github.com/advisories/GHSA-c859-jr93-m5j4) findings.

## Deferred

Latest registry majors are ESLint/@eslint/js 10, jest-dom 8, Node types 26, plugin-react 6, Vitest/coverage 5, globals 17, jsdom 31, Tailwind 4, TypeScript 7, and Vite 8. React Refresh 0.5 is also outside the current range. No migrations were attempted; each needs separate release-note review and validation.

React Hooks 7.1.1 remains deferred because the prior review documented additional lint errors. Other nonsecurity updates (Clerk, Supabase, Router, user-event, type packages, Autoprefixer and PostCSS) were deliberately left for a separate batch. Clerk's deprecated package requires migration to @clerk/react; ESLint 9 also emits an unsupported-version notice.

## Verification

Node 26.12.1 / npm 11.20.0. Clean npm ci with dev dependencies and lifecycle scripts disabled succeeds. Production build passes. All 20 test files / 112 tests pass using local Supabase URL and dummy publishable-key placeholders. Full npm audit reports zero findings. Lint passes, with output byte-for-byte identical before and after. Live authentication, Supabase, Edge deployments and Windows execution were not exercised.
