# ADR-0003: The chat agent reads tenant data with public privileges, not with the service role

- **Status:** Accepted as the target design; the running version still uses the service role with explicit filters
- **Architecture:** [05 Self-Serve Multi-Tenant Guide SaaS](../README.md)

## Context

The agent runs in an Edge Function, where the service-role key is available. The service role bypasses RLS. The running version of the agent uses it and filters explicitly (`is_secure = false`, the property's ID, published content). That is correct as long as every query carries every filter, today and after every future change. A missing filter would put door codes or another tenant's data into a prompt, and from there into an answer.

The agent only ever needs what an anonymous guest of that guide may see.

## Decision

1. The agent's database client uses the **publishable key without a user session**, so every query runs as `anon` and RLS applies exactly as it does for a guest in the browser.
2. The service-role client is not created in the agent function at all.
3. Secure blocks are unreachable for the agent by construction: they are only returned by the access-code function, which the agent never calls.
4. A test asserts that the agent's context for a guide with secure blocks contains none of their content.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Public privileges (RLS applies)** | Same security boundary as the guest UI; a query bug can't widen access | Needs public read policies that fit the agent's queries |
| Service role + explicit filters | Flexible queries | Every query must be right forever; a review miss leaks secrets into prompts |
| Dedicated database role for the agent | Fine-grained grants | Another role and set of policies to maintain; little gain over `anon` here |

## Consequences

- **Positive:** The agent can't leak what the guest couldn't see anyway; prompt injection can't reach secure content because it is never in context.
- **Negative:** Content the agent needs must be publicly readable through policies (it already is for the guide UI).
- **Revisit when:** the agent needs per-guest data (for example, this guest's booking), which would require passing the guest's own verified identity and policies for it, never the service role.
