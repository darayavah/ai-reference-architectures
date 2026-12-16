# ADR-0001: Schema-first extraction with mandatory evidence per field

- **Status:** Accepted
- **Architecture:** [02 Agentic Contract & Document Processing](../README.md)

## Context

Extracted data goes straight into the CLM and ERP and drives renewal reminders and signing. A wrong value costs money; an invented value for a clause that doesn't exist is worse than an empty field. Reviewers need to check values quickly without reading the whole contract. Downstream systems need stable, typed data.

Free-text summaries ("summarize the key terms") are easy to demo but can't be validated, compared or loaded into systems.

## Decision

1. Define a **JSON schema per document type** (NDA, MSA, SaaS, DPA, amendment), versioned in the configuration registry and owned jointly by legal ops and engineering.
2. Use the model provider's **structured output / schema-constrained generation** so every response parses against the schema.
3. Every field contains `value`, `evidence` (`quote`, `page`) and `status` (`found` | `not_present` | `ambiguous`).
4. A deterministic validator checks that each quote **exists in the normalized document text** on the stated page. Ungrounded fields are treated as unverified, whatever the model claims.
5. Schema changes are versioned. Extracted records store the schema version, so historical data stays interpretable.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Schema + evidence + grounding check** | Typed, loadable data; reviewers jump to the evidence; invented values are detectable | Schema design effort per type; slightly more output tokens |
| Free-text summary | Fast to build | Not machine-readable; can't validate; reviewers must re-read the contract |
| Schema without evidence | Simpler output | No way to verify values automatically; reviewers must search the document |
| Template/zone-based IDP (classic) | Very accurate on fixed forms | Contracts aren't fixed forms; breaks on every new counterparty layout |
| Fine-tuned extraction model | Potentially cheaper at high volume | Needs large labelled data first; schema changes require retraining |

## Consequences

- **Positive:** The validator can catch the most dangerous error class (plausible invented values) without an LLM; review is faster; data quality is measurable per field.
- **Negative:** Schemas must be maintained as legal needs change; quotes across page breaks or tables need fuzzy matching logic.
- **Revisit when:** a stable set of corrections is large enough that fine-tuning a smaller extraction model would reduce cost without losing accuracy in evals.
