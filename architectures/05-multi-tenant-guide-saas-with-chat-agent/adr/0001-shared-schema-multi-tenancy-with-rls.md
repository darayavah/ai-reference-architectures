# ADR-0001: Shared schema for all tenants, with the property as tenant root and isolation enforced by RLS

- **Status:** Accepted
- **Architecture:** [05 Self-Serve Multi-Tenant Guide SaaS](../README.md)

## Context

The product must onboard tenants with zero manual steps, run as a one-person operation, and stay cheap per tenant, because most customers are single holiday apartments on a small subscription. Hosts edit their own content through the browser with the publishable key, so the frontend can't be trusted to filter data. Some tenants are managed by agencies (partners) or shared with co-hosts.

## Decision

1. All tenants share **one Postgres schema** in one Supabase project.
2. **`properties` is the tenant root.** Every tenant table references it directly or through a parent (block → translation).
3. **RLS on every table.** Policies call shared `security definer` helpers (`user_has_property_edit_access`, `has_role`) with a fixed `search_path`, so the "who may edit" rule exists once: owner, co-host with shared access, managing partner, or admin.
4. Anonymous guests get **read-only** policies on published, non-secure content; writes from guests (inquiries, bookings) go through Edge Functions that validate input.
5. Shared reference data (languages, regions, regional content, templates) has no tenant column and is read-only for non-admins.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Shared schema + RLS** | New tenant = new rows; one migration history; cross-tenant features (regional content, partner dashboards) are simple queries | Isolation depends on policy correctness; noisy neighbours share one database |
| Schema per tenant | Stronger separation; per-tenant restore | Migrations multiplied by tenants; connection and tooling overhead; cross-tenant queries are hard |
| Project per tenant | Full isolation; per-tenant region | Cost and operations per tenant are impossible for small subscriptions; onboarding needs provisioning |
| Filter in the API layer only | Familiar | Every query must remember the filter; one mistake leaks data; the publishable-key client can bypass it |

## Consequences

- **Positive:** Zero-touch onboarding; infrastructure cost nearly flat per tenant; partners and co-hosts are rows, not deployments.
- **Negative:** Policy mistakes are the main risk, so policies need tests (pgTAP) and the Supabase Security Advisor; a heavy tenant affects everyone.
- **Revisit when:** a customer needs data residency or contractual isolation, or a single tenant's load dominates the database.
