# AI Platform Foundations

The shared capabilities every architecture in this repository relies on. In an enterprise these are built **once**, as a platform, so each new use case doesn't rebuild them. In a first project they can start as thin libraries and grow into services.

```mermaid
flowchart TB
    subgraph APPS["Use cases"]
        A1["Knowledge Assistant"]
        A2["Document Processing"]
        A3["Support Agent"]
    end

    subgraph PLATFORM["AI Platform"]
        GW["LLM Gateway<br/>routing · fallback · quotas · caching"]
        GR["Guardrails Service<br/>PII · injection · content policy"]
        PR["Prompt & Config Registry<br/>versioned prompts, model params"]
        EV["Evaluation Harness<br/>datasets · judges · CI gates"]
        OB["Observability<br/>OTel traces · token & cost metrics"]
    end

    subgraph PROVIDERS["Model providers"]
        P1["Managed frontier models"]
        P2["Smaller / cheaper models"]
        P3["Self-hosted open-weight models"]
    end

    A1 & A2 & A3 --> GR --> GW
    A1 & A2 & A3 -.-> PR
    GW --> P1 & P2 & P3
    GW -.-> OB
    EV -.-> A1 & A2 & A3
```

---

## 1. LLM Gateway

A single entry point for all model calls.

| Capability | Why it matters |
|------------|----------------|
| **Provider abstraction** | Applications call one API; models can be swapped without code changes |
| **Routing** | Send simple tasks (classification, query rewrite) to small models and hard reasoning to frontier models |
| **Fallback & retries** | Fail over to a secondary model/region on outage or rate limit |
| **Quotas & budgets** | Per team / use case token budgets; stop runaway agents before the invoice does |
| **Credential isolation** | Apps never hold provider API keys |
| **Caching** | Use provider prompt caching for long static prefixes; exact-match response caching where safe |
| **Audit logging** | Who called which model, with which prompt version, at what cost |

**Build vs. buy:** cloud-native options (Bedrock, Azure AI Foundry, Vertex AI) cover part of this within one cloud. Open-source gateways (e.g. LiteLLM) or API-management products (e.g. Azure APIM, Kong) cover multi-provider routing. Most enterprises end up with a thin custom layer on top of one of these.

## 2. Guardrails

Applied on input and output, configured per use case:

- **Input:** prompt-injection detection, PII detection/redaction, topic/scope filters, size limits
- **Output:** PII leakage, policy/compliance checks, schema validation for structured outputs, groundedness checks for RAG
- **Tool calls (agents):** authorization through a policy engine, not through the prompt. See [architecture 03](../architectures/03-agentic-customer-support/)

Guardrails reduce risk but do not remove it. The architecture limits the **blast radius**: least-privilege tools, scoped credentials, and human approval for consequential actions.

## 3. Prompt & Configuration Registry

Prompts are code. They are versioned, reviewed, tested against the evaluation set, and deployed together with their model and parameters as one **configuration**. Every production trace records the configuration version, so any answer can be traced back to exactly what produced it.

## 4. Evaluation Harness

| Layer | What | When |
|-------|------|------|
| **Golden datasets** | Curated inputs with expected outputs or reference sources, built with domain experts | Maintained continuously |
| **Offline evals** | Deterministic checks + LLM-as-judge (calibrated against human labels) | Every prompt/model/config change, gated in CI |
| **Online evals** | Sampled production traffic scored by judges; user feedback signals | Continuous |
| **Human review** | Expert review of samples and of judge disagreements | Weekly / per release |

Rule of thumb: **no configuration ships without beating or matching the current production configuration on the golden set.**

## 5. Observability

- **Tracing:** OpenTelemetry with GenAI semantic conventions. One trace per request covering retrieval, model calls, tool calls and guardrail decisions
- **Metrics:** latency per stage, tokens in/out, cost per request and per business outcome, error and fallback rates, guardrail trigger rates
- **Tooling options:** Langfuse, Arize Phoenix, LangSmith, or cloud-native (CloudWatch/X-Ray, Application Insights, Cloud Trace)
- **Privacy:** traces contain user data. Apply the same retention, access control and PII redaction as the source systems

## 6. Model selection

| Tier | Typical use | Selection criteria |
|------|-------------|--------------------|
| **Frontier** | Complex reasoning, agent planning, nuanced generation | Quality on your eval set first, then cost/latency |
| **Small / fast** | Classification, routing, query rewriting, extraction from clean text | Latency and cost at acceptable quality |
| **Embedding / rerank** | Retrieval | Retrieval metrics on your own corpus and languages |
| **Self-hosted open-weight** | Strict data residency, air-gapped, very high steady volume | Total cost of ownership incl. GPUs and ops team |

Model choice is a **configuration decision validated by evals**, not an architecture decision. The architecture only needs to make switching cheap.
