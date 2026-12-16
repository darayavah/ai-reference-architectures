# ADR-0002: Enforce permissions at retrieval with a pre-filter on synced ACLs

- **Status:** Accepted
- **Architecture:** [01 Enterprise Knowledge Assistant](../README.md)

## Context

A previous pilot was stopped because it showed restricted HR content to unauthorized users. Security will only approve the assistant if it can show that **a user can never receive content, directly or summarized, from a document they cannot open in the source system**.

Options differ in where the check happens and how fresh the permission data is.

## Decision

1. The ingestion pipeline syncs each document's **ACL as a list of principal IDs** (users and groups) onto every chunk's metadata.
2. At query time the orchestrator resolves the user's **transitive group memberships** from the IdP (short-TTL cache) and adds them as a **filter inside the search query**. Unauthorized chunks are never returned by the index, so they never reach the reranker or the model.
3. Permission-change events are processed on a **separate, prioritized path** from content changes, plus a nightly full ACL reconciliation.
4. For sources or documents where staleness is unacceptable (e.g. HR case files), we add a **query-time check** against the source API for the final top-k documents.
5. **Canary documents** with restricted access are seeded in every source; automated tests assert that test users without access never retrieve them.

Never: putting permission rules in the prompt, or asking the model to "not reveal" restricted content.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Pre-filter with synced ACLs** (+ query-time check for sensitive sources) | Fast; unauthorized data never leaves the index; works with any model | ACL sync must be reliable; small staleness window |
| Post-filter after retrieval | Simple to add | Top-k fills up with forbidden results, so users get poor answers; easy to misimplement |
| Query-time check against source for every result | Always fresh | Adds latency to every query; source APIs throttle; complex for 50 candidates |
| Separate index per permission group | Strong isolation | Explodes with real-world group structures; duplicates content |
| Instructing the model not to reveal content | — | Not a security control. Prompt injection and model error make it unreliable |

## Consequences

- **Positive:** Security can verify the property with automated tests; model choice has no effect on access control.
- **Negative:** The ACL sync becomes a security-critical component and needs monitoring, alerting and tests. Sources with complex inheritance (e.g. SharePoint broken inheritance) need careful connector logic.
- **Revisit when:** a source offers a reliable real-time permission API fast enough to check at query time, or the IdP model changes (e.g. attribute-based access).
