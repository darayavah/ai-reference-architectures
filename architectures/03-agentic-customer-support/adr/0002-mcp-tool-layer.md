# ADR-0002: Expose backend capabilities as MCP servers owned by domain teams

- **Status:** Accepted
- **Architecture:** [03 Agentic Customer Support](../README.md)

## Context

The agent needs capabilities from several backend systems (order management, payments, CRM, carriers, knowledge base). Each is owned by a different team. The same capabilities will be reused by other AI use cases: the human-agent copilot, internal assistants, future voice agents, and possibly third-party agent platforms.

Writing tool wrappers inside the agent's codebase ties tool design to one application and puts backend knowledge in the wrong team. Pointing the agent at raw REST APIs gives it large, noisy payloads and operations that were designed for UIs, not for an LLM.

## Decision

1. Backend capabilities are exposed as **Model Context Protocol (MCP) servers**, one per domain (orders & shipping, returns & refunds, customer profile, knowledge search, hand-off).
2. Each MCP server is **owned by the domain team** that owns the backend, like any other API they publish.
3. Tools are **designed for agents:** task-level operations (`initiate_refund`, not `POST /transactions`), compact responses with only the needed fields, clear descriptions and error messages the model can act on, dry-run mode for writes, idempotency keys.
4. MCP servers **authenticate the caller with the customer-scoped token** passed from the conversation and call the policy engine before every write (see [ADR-0003](0003-action-risk-tiers.md)).
5. A **tool registry** lists available servers, versions and owners; the agent runtime only connects to approved servers.
6. Tool descriptions are part of the evaluated configuration: a change in a tool description runs the simulation suite.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **MCP servers per domain** | Standard protocol; reusable across agents, copilots and platforms; clear ownership; framework-agnostic | Another service per domain to run; MCP security model requires careful auth design |
| Tools as functions inside the agent app | Fastest to start | Not reusable; backend logic lives in the wrong team; every new agent re-implements |
| Agent calls raw REST APIs (OpenAPI spec as tools) | No new code | Large payloads waste tokens; UI-shaped operations confuse the model; hard to add dry-run and policy checks |
| Framework-specific tool plugins | Integrated with one framework | Lock-in to that framework; harder to share across teams |

## Consequences

- **Positive:** One set of well-designed tools serves many AI use cases; domain teams control how their systems are used by agents; switching agent framework or model provider doesn't affect tools.
- **Negative:** Domain teams need guidance and templates for agent-oriented tool design; MCP server auth, versioning and monitoring become platform concerns.
- **Revisit when:** the protocol or ecosystem changes significantly, or a platform-native tool mechanism offers the same reuse with less operational effort.
