# ADR-0001: One Supabase organization per tier, not one organization with naming conventions

- **Status:** Accepted
- **Architecture:** [04 Supabase Internal Developer Platform](../README.md)

## Context

Sandboxes and production services need different guardrails: a hard spend ceiling and open membership for experiments; SSO, project-scoped roles, audit logs and backups for production. In Supabase, the subscription plan, the spend cap, SAML SSO and platform audit logs are set **per organization**, not per project. Project-scoped roles and the Read-only role are only available on Team and Enterprise plans.

A single organization forces one choice for all projects: either every sandbox carries production-grade cost and process, or production runs without the controls it needs.

## Decision

Map tiers to organizations:

1. **Sandbox org** (Pro): every developer is a member with the organization-level Developer role; spend cap on; production data forbidden by policy; idle projects paused.
2. **Production org** (Team or Enterprise): SAML SSO; project-scoped roles only; platform audit logs; PITR for tier-1 data; log drains.
3. **Regulated org** (optional, Enterprise): only when compliance programmes (for example HIPAA) require separate settings.

Projects move between tiers only by graduation ([ADR-0003](0003-graduate-by-reprovisioning.md)), never by changing a label.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Organization per tier** | Controls match risk; spend cap protects experiments; production gets SSO and audit | More organizations to manage; a plan fee per paid organization |
| One organization, tier in the project name | Simple; one invoice | No way to have a spend cap for sandboxes and none for production; everyone sees everything without project-scoped roles |
| Organization per team | Clear cost per team | Dozens of plans and settings to keep consistent; teams still need sandbox and production separation inside |
| Personal accounts for sandboxes | No platform cost | No ownership, no offboarding, no visibility; the problem this platform exists to solve |

## Consequences

- **Positive:** Experiments have a hard cost ceiling; production has identity and audit controls; the boundary is enforced by the platform, not by discipline.
- **Negative:** The registry, not the organization, has to carry team and cost-center attribution; membership is managed in two or three places (automated by the portal).
- **Revisit when:** Supabase offers per-project spend limits or per-project SSO and audit settings, which would make a single organization viable.
