# ADR-0003: Graduate to production by re-provisioning from migrations, not by promoting the sandbox

- **Status:** Accepted
- **Architecture:** [04 Supabase Internal Developer Platform](../README.md)

## Context

A successful sandbox accumulates history: test users, sample data that may include copied real data, keys that were pasted into chats, dashboard-made tables and functions, settings changed while experimenting. Transferring that project into the production organization would carry all of it into production.

## Decision

1. Graduation creates a **new project in the production organization** through the provisioner, with baseline settings and project-scoped roles.
2. The schema comes **only from the migration history** in the team's repository. If the sandbox has objects that aren't in migrations, the team writes migrations first; the drift diff shows what is missing.
3. Reference data is loaded by a reviewed seed or import script; user data is never copied from a sandbox.
4. New keys and secrets are issued for production; nothing is copied from the sandbox.
5. The sandbox stays a sandbox and follows the idle policy.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Re-provision from migrations** | Clean, reproducible production; proves the repo is complete; fresh keys | A day of setup; teams without migrations must catch up first |
| Transfer the sandbox project to the production org | Fastest; keeps URL and data | Carries test users, unknown objects, possibly leaked keys and copied data into production |
| Promote the sandbox in place by changing its tier label | No work | Production on a project that has no history of control; defeats the org-per-tier boundary |

## Consequences

- **Positive:** Every production project can be rebuilt from Git; graduation doubles as a disaster-recovery test.
- **Negative:** Graduation takes longer for teams that worked in the dashboard; the URL changes, so clients need new configuration.
- **Revisit when:** teams work migrations-first from day one and the extra project creation is the only remaining cost (then automate it fully, but keep the rule).
