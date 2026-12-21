# ADR-0002: Migrations in Git are the only path to a production schema

- **Status:** Accepted
- **Architecture:** [04 Supabase Internal Developer Platform](../README.md)

## Context

The dashboard SQL editor makes schema changes instant, which is ideal in a sandbox and dangerous in production: changes are untested, unreviewed, invisible in Git, and missing from every other environment. RLS policies are part of the schema, so an unreviewed edit can be a security change.

Developers keep content access to their projects (they need it to debug), so roles alone can't stop a dashboard edit in production.

## Decision

1. Every schema change in internal and production projects, including RLS policies, functions, grants and storage policies, is a **migration file in Git**.
2. Each pull request gets a **preview branch** built from migrations and seed, and CI gates (replay, lint, RLS tests, advisors) run against it.
3. Merges deploy through the branching deployment workflow to staging, then production.
4. The **drift scanner** diffs each production schema against its migration history daily. Any difference is a critical finding: either turned into a migration or reverted, within the finding's due date.
5. Emergency fixes in production are allowed, recorded as an exception in the governance log, and back-ported as a migration the same day.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Migrations only, drift detected** | Reproducible environments; reviewed security changes; preview branches test real changes | Slower for one-line fixes; needs drift tooling |
| Remove SQL access from developers in production | Prevents edits outright | Blocks debugging; pushes teams off the platform or to shared admin accounts |
| Dashboard changes with periodic schema dumps into Git | No change for developers | History without review or tests; environments still diverge |

## Consequences

- **Positive:** Production can be rebuilt from Git; every RLS change is reviewed and tested; staging matches production.
- **Negative:** Teams must learn the migration workflow (the golden-path template and local development make it cheap); detection is after the fact.
- **Revisit when:** the platform can enforce migration-only changes natively per project without removing debugging access.
