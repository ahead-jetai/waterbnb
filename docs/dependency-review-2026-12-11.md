# Dependency review — 2026-12-11

No dependency changes were retained: installation and advisory resolution did not complete during this run, so upgrades could not be verified safely.

## Discovery

The tracked application manifests are package.json and package-lock.json. Direct requirements use caret ranges except TypeScript (~5.9.3); the npm lockfile pins resolutions. skills-lock.json tracks agent skills. Supabase functions separately import npm:stripe@22, npm:@supabase/supabase-js@2, and npm:jose@5 without a tracked Deno lockfile. npm audit does not cover that graph.

The registry survey returned candidate versions Clerk 5.61.12, Supabase 2.120.0, and React Router 7.18.7. It omitted installed-version fields because node_modules was absent; this is not a complete installed dependency survey. These candidates remain deferred.

## Verification and limitations

Node 26.12.1 and npm 11.20.0 were available. npm ci and npm audit spent several minutes resolving registry data and were stopped without a completed result. A separate registry HTTP probe succeeded, so total registry unavailability is not established. Build, tests (with local Supabase placeholders), and lint were attempted, but failed because tsc, vitest, and eslint were not installed. No current vulnerability count or successful validation is claimed.

The November review documented seven moderate findings and a react-hooks update that added lint errors; those are historical findings requiring a fresh audit, not current results. Release-note retrieval also failed in this run. No majors or risky migrations were attempted.

## Follow-up

Retry a clean npm ci, a complete npm outdated/audit survey, and release-note review before selecting upgrades. Group related packages, preserve the existing range policy, and run build, tests, and baseline-comparable lint. Treat Clerk's package migration, major tooling upgrades, and Edge Function dependency pinning as separate work requiring integration validation.
