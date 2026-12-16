# AI Solution Reference Architectures

Reference architectures for production AI systems, written the way I would present them to a customer's architecture board.

Each one starts from a concrete business problem and works through requirements, component design, data flows, key decisions (as ADRs), security and compliance, evaluation, cost, and failure modes. They are **vendor-neutral at the core**, with mappings to AWS, Azure, GCP and open-source building blocks.

> These are concept architectures, not products. The scenarios are composites of common enterprise situations. Numbers in them are design targets, not measured benchmarks.

---

## Architectures

| # | Architecture | Business problem | Key patterns |
|---|--------------|------------------|--------------|
| 01 | [Enterprise Knowledge Assistant (RAG)](architectures/01-enterprise-rag-assistant/) | Employees can't find answers spread across SharePoint, Confluence and file shares | Hybrid retrieval, reranking, permission-aware search, cited answers, evaluation gates in CI |
| 02 | [Agentic Contract & Document Processing](architectures/02-agentic-document-processing/) | Legal/procurement manually reviews thousands of inbound contracts a month | Schema-first extraction, durable workflows, confidence-based human review, playbook checks, e-signature hand-off |
| 03 | [Agentic Customer Support with Human-in-the-Loop](architectures/03-agentic-customer-support/) | Contact center is overloaded with tier-1 requests that need backend actions (refunds, changes) | Tool-using agents, MCP integration layer, action risk tiers, policy engine, on-behalf-of identity, human hand-off |

The three build on each other: **01** is the retrieval capability, **02** adds structured extraction and workflow, **03** adds autonomous actions. All three sit on the shared [AI platform foundations](docs/foundations.md).

```mermaid
flowchart LR
    F["AI Platform Foundations<br/>gateway · evals · observability · guardrails"]
    A1["01 Knowledge Assistant<br/>retrieve + answer"]
    A2["02 Document Processing<br/>extract + decide"]
    A3["03 Customer Support Agent<br/>reason + act"]
    F --> A1 & A2 & A3
    A1 -- "knowledge retrieval as a tool" --> A3
    A1 -- "clause library retrieval" --> A2
```

---

## How each architecture is structured

Every architecture follows the same [template](templates/architecture-template.md), so they can be compared side by side:

1. **Context:** the business problem, who has it, what it costs today
2. **Discovery questions:** what I would ask the customer before designing anything
3. **Requirements:** functional and non-functional, with measurable targets
4. **Architecture:** component diagram, then a walk through each component
5. **Key flows:** sequence diagrams for the important paths
6. **Design decisions:** short summary, with full reasoning in [ADRs](templates/adr-template.md)
7. **Security & compliance:** threat model highlights, GDPR, EU AI Act
8. **Evaluation & observability:** how we know it works, offline and in production
9. **Cost model:** the cost drivers and the levers to pull
10. **Failure modes:** what breaks, how we notice, what we do
11. **Cloud mapping:** the same design on AWS, Azure, GCP and open source
12. **Delivery roadmap:** MVP to production in phases

---

## Principles across all architectures

- **Start from the business metric, not the model.** Every design names the KPI it moves (time to answer, straight-through rate, containment rate) and how it's measured.
- **Deterministic where possible, agentic where needed.** Use workflows for known steps. Use LLM reasoning only where the input is truly unstructured or the path can't be known in advance.
- **Retrieval and prompting before fine-tuning.** Fine-tuning is an optimization for a proven use case, not a starting point.
- **Enforce permissions in the data layer, never in the prompt.** The model only ever sees what the user is allowed to see.
- **Evaluation is a component, not a phase.** Golden datasets, automated evals in CI, and online metrics are designed in from day one.
- **Human-in-the-loop by risk, not by volume.** People review what is uncertain or consequential, not a random sample of everything.
- **Model-agnostic by design.** An LLM gateway separates applications from providers, so models can be swapped, routed and failed over.

---

## Repository layout

```
.
├── architectures/
│   ├── 01-enterprise-rag-assistant/
│   │   ├── README.md          # the architecture
│   │   └── adr/               # architecture decision records
│   ├── 02-agentic-document-processing/
│   └── 03-agentic-customer-support/
├── docs/
│   └── foundations.md         # shared AI platform layer
└── templates/
    ├── architecture-template.md
    └── adr-template.md
```

Diagrams are written in [Mermaid](https://mermaid.js.org/) so GitHub renders them inline and they stay versioned with the text.

---

## About

Solution Architect / AI Engineer focused on taking generative AI from proof-of-concept to production in enterprise environments.

<!-- TODO: add name, LinkedIn, contact -->
