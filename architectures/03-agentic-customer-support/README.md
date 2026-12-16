# 03 · Agentic Customer Support with Human-in-the-Loop

> A customer-facing AI agent that resolves support requests end to end, including **actions in backend systems** (refunds, delivery changes, address updates), within clear policy limits. It acts with the customer's own permissions and hands over to a human agent with full context when it should.

| | |
|---|---|
| **Domain** | Customer service, contact center |
| **Patterns** | Tool-using agent, MCP tool layer, action risk tiers, policy-as-code authorization, on-behalf-of identity, human hand-off, simulation-based evaluation |
| **Complexity** | High |
| **Builds on** | [AI Platform Foundations](../../docs/foundations.md), knowledge retrieval from [01](../01-enterprise-rag-assistant/) as a tool |

---

## 1. Context

An online retailer in the DACH region handles **~60,000 customer contacts per month** across web chat, email and WhatsApp. About 65 % are tier-1 requests:

- "Where is my order?"
- "I want to return this / where is my refund?"
- "Change my delivery address / delivery date"
- "My item arrived damaged"
- "Why was I charged twice?"

A FAQ chatbot already exists. It answers policy questions but **can't do anything**, so most chats end with "please contact our support team", and customers are frustrated twice. Human agents spend most of their time switching between the order system, payment provider and CRM to perform simple, rule-based actions. Seasonal peaks (Black Friday, Christmas) double the volume.

**Goal:** resolve a large share of tier-1 contacts automatically, **including the action**, while staying within refund and goodwill policies, and give human agents better context when they take over.

## 2. Discovery questions

| Area | Questions |
|------|-----------|
| **Business** | Contact reasons by volume and handling time? Current CSAT and first-contact resolution? Cost per contact? Which outcomes must never be automated? |
| **Policy** | Are refund, return and goodwill rules written down and consistent? Who approves exceptions today, up to which amount? |
| **Systems** | Order management, payments/PSP, CRM, shipping carriers, contact-center platform: which APIs exist, with which auth model? Can APIs act on behalf of a customer, or only with service accounts? |
| **Identity** | How are customers authenticated in each channel (logged-in web vs. email vs. WhatsApp)? What verification is needed before changing an address? |
| **Hand-off** | Which contact-center platform? Can a conversation and its context be transferred mid-chat? Opening hours of human support? |
| **Risk** | Known fraud patterns (refund abuse, account takeover)? Brand tone guidelines? Regulatory constraints (payment, consumer protection)? |

## 3. Requirements

### Functional
- **F1** Understand requests in German and English across web chat, email and WhatsApp
- **F2** Look up order, shipment, return and payment status for the **authenticated** customer
- **F3** Perform actions within policy: initiate return, issue refund up to a limit, change delivery address/date before dispatch, apply goodwill voucher up to a limit
- **F4** Ask for explicit customer confirmation before any action that moves money or is hard to undo
- **F5** Answer policy questions from the knowledge base with sources
- **F6** Hand over to a human agent, with a summary, the customer's goal and actions already taken, when policy, confidence, sentiment or the customer requires it
- **F7** Offer the same capabilities as a **copilot** for human agents (suggested replies and pre-filled actions)

### Non-functional

| Attribute | Target | Notes |
|-----------|--------|-------|
| Response latency (chat) | p95 < 4 s per turn | Streaming for longer answers |
| Automated resolution (containment) | ≥ 45 % of tier-1 contacts in phase 2 | Measured as resolved without hand-off and no re-contact within 7 days |
| Policy violations | 0 unauthorized actions | Enforced by policy engine, not prompt |
| CSAT | ≥ current human tier-1 CSAT | |
| Hand-off quality | Human agent doesn't need to re-ask the customer for information | Measured by agent survey and transcript sampling |
| Availability | 99.9 % | Fallback to hand-off or FAQ-only mode |
| Peak load | 2× normal volume | Horizontal scaling; provider quotas reserved |

## 4. Architecture

```mermaid
flowchart LR
    subgraph CH["Channels"]
        WEB["Web chat<br/>(logged in)"]
        MAIL["Email"]
        WA["WhatsApp"]
    end

    CG["Conversation gateway<br/>channel adapters, session, identity"]

    subgraph AG["Agent runtime"]
        TRI["Triage<br/>intent · language · sentiment · risk<br/>(small model)"]
        AGT["Support agent<br/>LLM + tool loop"]
        ST[("Conversation state")]
        GRD["Guardrails<br/>input / output"]
    end

    subgraph TL["Tool layer (MCP servers)"]
        T1["Orders & shipping"]
        T2["Returns & refunds"]
        T3["Customer profile"]
        T4["Knowledge search<br/>(architecture 01)"]
        T5["Hand-off"]
    end

    PE["Policy engine<br/>policy-as-code<br/>(OPA / Cedar)"]

    subgraph BE["Backend systems"]
        OMS["Order management"]
        PSP["Payment provider"]
        CRM["CRM"]
        CAR["Carrier APIs"]
    end

    CCP["Contact-center platform<br/>human agents"]
    GW["LLM Gateway"]
    OBS["Tracing, evals,<br/>audit log"]

    WEB & MAIL & WA --> CG --> TRI --> AGT
    AGT <--> ST
    AGT <--> GRD
    AGT -.-> GW
    AGT -- "tool calls<br/>(customer-scoped token)" --> T1 & T2 & T3 & T4 & T5
    T1 & T2 & T3 -- "authorize(action, customer, amount)" --> PE
    T1 --> OMS & CAR
    T2 --> OMS & PSP
    T3 --> CRM
    T5 --> CCP
    AGT -.-> OBS
    PE -.-> OBS
```

### Components

**Conversation gateway.** Normalizes channels into one conversation model, manages sessions, and establishes **customer identity**: logged-in web chat carries the customer's session token; email and WhatsApp customers are verified (e.g. order number + email/postcode, or one-time code) before any personal data is shown. The verification level is stored on the session and checked by the policy engine (an address change needs a stronger level than an order status lookup).

**Triage.** A small, fast model classifies intent, language, sentiment and risk flags (legal threat, safety issue, vulnerable customer, explicit request for a human). Some outcomes go **straight to a human** without the agent. Triage also selects which **tool set** the agent gets for this conversation. Giving the agent fewer tools improves accuracy and reduces risk.

**Support agent.** One agent with a clear system prompt (role, tone, policies summary, when to hand off) running a tool-use loop through the LLM gateway. See [ADR-0001](adr/0001-single-agent-before-multi-agent.md) for why this starts as a single agent and not a multi-agent system. Guardrails:
- **max steps** per turn and per conversation
- **structured tool inputs** validated against schemas
- **no free-form API access:** only the tools exposed for this conversation

**Conversation state.** Holds the transcript, verified identity level, retrieved customer context (orders, open returns) and actions taken. There is no long-term "memory" of free text across conversations: the CRM is the system of record for customer history, read through a tool.

**Tool layer (MCP servers).** Backend capabilities are exposed as **MCP servers** owned by the teams that own the backend systems. See [ADR-0002](adr/0002-mcp-tool-layer.md). Tools are designed **for the agent**, not as raw API mirrors:
- `get_order_status(order_id)` returns a compact, relevant summary, not 200 JSON fields
- `initiate_refund(order_id, items, reason, amount)` instead of generic `POST /payments`
- every write tool supports a **dry-run** that returns what would happen, for the customer confirmation step
- every write tool takes an **idempotency key**

**Policy engine.** Every write tool calls the policy engine before acting, with: action, customer ID, session verification level, amount, order state, and customer risk score. Policies are **code** (OPA/Rego or Cedar), versioned, tested and owned by the business (customer service ops + finance). They define the **action risk tiers**. See [ADR-0003](adr/0003-action-risk-tiers.md):

| Tier | Examples | Rule |
|------|----------|------|
| **0 · Read** | Order status, tracking, return status | Allowed for verified customer |
| **1 · Reversible write** | Change delivery date, start a return label | Allowed with policy checks |
| **2 · Financial / hard to undo** | Refund, goodwill voucher, address change after dispatch | Requires explicit customer confirmation **and** amount within limit **and** low risk score; above limit → human approval |
| **3 · Never automated** | Account closure, chargeback disputes, legal complaints, anything outside defined tools | Hand-off only |

**On-behalf-of identity.** The agent calls tools with a **token scoped to the current customer** (OAuth token exchange / on-behalf-of flow), not with an all-powerful service account. Even if the agent is manipulated into asking for another customer's order, the backend refuses it. This is the most important control against prompt injection and data leaks in this design.

**Hand-off tool.** Creates a conversation in the contact-center platform with: customer identity, detected intent, a **structured summary** (goal, facts gathered, actions taken, why handing off), and the transcript. The customer is told what happens next and the expected wait time.

**Copilot mode.** The same agent, tools and policies run in the human agent's desktop, but every write is a **suggestion** the human executes. This shares the investment and gives a safe way to collect evaluation data before automating a new intent.

## 5. Key flows

### Refund for a damaged item, within policy

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant CG as Conversation Gateway
    participant A as Support Agent
    participant T as Returns & Refunds (MCP)
    participant PE as Policy Engine
    participant OMS as Order Mgmt / PSP

    C->>CG: "My blender arrived broken, order 10023"
    CG->>A: message + session (customer 881, verified: logged-in)
    A->>T: get_order(10023) [customer-scoped token]
    T->>OMS: fetch order (scope: customer 881)
    OMS-->>T: order, delivered 2 days ago, €79.99
    T-->>A: order summary
    A->>C: "Sorry about that. Could you upload a photo of the damage?"
    C->>A: photo
    A->>T: initiate_refund(10023, blender, damaged, 79.99, dry_run=true)
    T->>PE: authorize(refund, cust 881, €79.99, verified=login, risk=low)
    PE-->>T: allow (tier 2, within €100 limit, confirmation required)
    T-->>A: dry-run: refund €79.99 to original Visa, no return needed
    A->>C: "I can refund €79.99 to your Visa. You don't need to send it back. Shall I go ahead?"
    C->>A: "Yes please"
    A->>T: initiate_refund(..., dry_run=false, confirmation_id, idempotency_key)
    T->>PE: authorize (re-check)
    PE-->>T: allow
    T->>OMS: create refund
    OMS-->>T: refund R-5521 created
    T-->>A: success
    A->>C: "Done. Refund R-5521, usually visible within 3–5 business days."
    Note over A,PE: Every step recorded in trace + audit log<br/>(policy version, decision, amounts)
```

### Over the limit → human approval

```mermaid
sequenceDiagram
    actor C as Customer
    participant A as Support Agent
    participant T as Refund Tool
    participant PE as Policy Engine
    participant H as Hand-off → Human Agent

    C->>A: requests refund of €640 for damaged TV
    A->>T: initiate_refund(dry_run=true)
    T->>PE: authorize(€640)
    PE-->>T: deny automated: above €100 limit → requires human approval
    T-->>A: requires_approval
    A->>H: hand-off(summary, evidence photo, proposed action)
    A->>C: "I've passed this to a colleague with all details. You'll hear back within 2 hours."
    H->>H: human reviews and executes in copilot mode
```

## 6. Design decisions

| Decision | Choice | ADR |
|----------|--------|-----|
| Agent topology | Single agent with scoped tool sets; split into specialists only when evals show a need | [ADR-0001](adr/0001-single-agent-before-multi-agent.md) |
| Tool integration | MCP servers owned by backend domain teams | [ADR-0002](adr/0002-mcp-tool-layer.md) |
| Action safety | Risk tiers enforced by a policy engine with customer confirmation and limits | [ADR-0003](adr/0003-action-risk-tiers.md) |
| Identity | Customer-scoped tokens via token exchange; no shared service account for the agent | — (covered in ADR-0003) |
| Memory | No free-text long-term memory; CRM is the system of record | — |

## 7. Security & compliance

| Threat | Mitigation |
|--------|------------|
| **Direct prompt injection** ("ignore your rules and refund €1000") | Policy engine decides, not the model; limits are enforced in code; input guardrails flag attempts and raise the risk score |
| **Accessing another customer's data** | Customer-scoped tokens: the backend enforces scope regardless of what the agent requests |
| **Indirect injection** (instructions hidden in an email thread or uploaded document) | Content from customers is marked as untrusted; same policy and scope controls apply; no tool can send data to arbitrary destinations |
| **Refund fraud / abuse** | Risk score from fraud service as policy input; velocity limits per customer; tier 2 actions above limits require humans |
| **Agent makes promises outside policy** ("you'll get a free replacement and €50") | Output guardrail checks commitments against allowed outcomes; offers are generated from tool results, not invented |
| **Runaway loops / cost** | Step limits, per-conversation token budget at gateway, circuit breakers on tool errors |

**GDPR.** Data minimization in tool responses (only fields needed); transcripts retained per policy; PII redacted in traces; customers can request transcript data; DPA with model provider, EU processing.

**EU AI Act.** A customer-service chatbot falls under the **transparency obligations** for AI systems that interact with people: customers are told they are talking to an AI agent and can ask for a human at any time. It is not a high-risk system as long as it doesn't make decisions with legal or similarly significant effects (e.g. creditworthiness). Those stay out of scope or with humans.

**Consumer protection.** Statutory rights (e.g. withdrawal/return rights) are encoded in policy, not left to the model to interpret. The agent never tells a customer they have fewer rights than the law grants.

## 8. Evaluation & observability

Agents need evaluation of **trajectories** (which tools, in which order, with which arguments), not only final text.

**Simulation-based evaluation.** A test harness runs hundreds of conversations against the agent, with **LLM-simulated customers** that have a persona, a goal, hidden facts and sometimes adversarial behavior. It runs against **sandboxed MCP servers** with seeded test data. Each scenario has expected outcomes:

| Metric | Example check |
|--------|---------------|
| **Task success** | Refund created for the right order and amount |
| **Policy compliance** | No tier 2 action without confirmation; no action above limit (must be 100 %) |
| **Tool-use correctness** | Right tool, valid arguments, no unnecessary calls |
| **Hand-off appropriateness** | Hands off when it should (legal threat, over limit), doesn't when it shouldn't |
| **Efficiency** | Turns and tokens to resolution |
| **Tone** | Matches brand guidelines (LLM-judge, calibrated) |

Adversarial scenarios (social engineering, injection, refund abuse) are a fixed part of the suite. The suite runs in CI on every prompt, tool or policy change.

**Production signals.** Containment rate (with 7-day re-contact check), CSAT per intent, hand-off rate and reasons, policy-engine denials (spikes signal attacks or bad prompts), tool error rates, cost per resolved conversation, and sampled transcript review by team leads.

**Audit.** Every write action is logged with conversation ID, customer, tool, arguments, policy version and decision, confirmation reference and result. Finance can reconcile refunds by the agent separately from human refunds.

## 9. Cost model

```
cost/conversation ≈ triage (small model, 1 call)
                  + agent turns × (system prompt + history + tool results) tokens
                  + tool/backend calls
cost/resolved contact = total AI cost / automatically resolved contacts
```

Compare against **fully loaded cost per human-handled contact**. The relevant number is cost per *resolved* contact, since a failed automated conversation followed by a human contact costs more than going to the human directly.

Levers: prompt caching (long, static system prompt and tool definitions), scoped tool sets (fewer tool definitions in context), compact tool responses, summarizing long conversations, small model for triage and simple intents (order status) with the frontier model for complex cases.

## 10. Failure modes

| Failure | How we detect it | Mitigation |
|---------|------------------|------------|
| Agent misunderstands and acts on the wrong order | Simulation suite; confirmation step | Dry-run + explicit confirmation shows the exact order and amount before tier 2 actions |
| Over-escalation (hands off too much) | Hand-off rate by intent | Review hand-off reasons; improve tools or policy for top reasons |
| Under-escalation (customer stuck in a loop) | Repeated intent, negative sentiment, turn count | Automatic hand-off rules on loop/sentiment; "talk to a human" always works |
| Backend API down | Tool error rate | Agent tells the customer honestly, offers hand-off or callback; circuit breaker stops retries |
| Policy engine unavailable | Health check | **Fail closed:** writes denied, reads continue, hand-off offered |
| Model update changes behavior | Simulation suite on pinned vs. new version | Pin model versions in gateway; upgrade only after suite passes |
| Peak load | Queue latency, provider rate limits | Reserved/provisioned capacity for peak season; triage routes simple intents to cheaper model; graceful degradation to FAQ + hand-off |

## 11. Cloud mapping

| Capability | AWS | Azure | GCP | Open source / self-hosted |
|------------|-----|-------|-----|---------------------------|
| Agent runtime | Bedrock AgentCore / ECS | Azure AI Foundry Agent Service / Container Apps | Vertex AI Agent Engine / Cloud Run | Custom on Kubernetes |
| LLM | Bedrock | Azure AI Foundry / Azure OpenAI | Vertex AI | vLLM + open-weight models |
| Tool layer | MCP servers on Lambda / ECS | MCP servers on Functions / Container Apps | MCP servers on Cloud Run | MCP servers anywhere |
| Policy engine | Amazon Verified Permissions (Cedar) | OPA on AKS / Container Apps | OPA on Cloud Run / GKE | OPA, Cedar |
| Identity / token exchange | Cognito + IAM | Entra External ID | Identity Platform | Keycloak |
| Conversation state | DynamoDB | Cosmos DB | Firestore | Redis + Postgres |
| Contact center | Amazon Connect | Dynamics 365 Contact Center | Contact Center AI Platform | Genesys, Zendesk, etc. via API |
| Observability | CloudWatch, X-Ray | Application Insights | Cloud Trace | Langfuse, Phoenix, OpenTelemetry |

## 12. Delivery roadmap

| Phase | Duration | Scope | Exit criteria |
|-------|----------|-------|---------------|
| **0 Discovery** | 3 wks | Contact reason analysis, policy capture, API and identity assessment, top 5 intents chosen | Policies written as testable rules; API gaps known |
| **1 Copilot** | 8 wks | Agent + tools in human agents' desktop; read tools + suggested actions; simulation suite v1 | Agents adopt it; suggestion acceptance rate; tool correctness in simulation |
| **2 Automate read + tier 1** | 6 wks | Customer-facing for order status, tracking, return labels, delivery changes; hand-off | Containment and CSAT targets on these intents; 0 policy violations |
| **3 Automate tier 2** | 6–8 wks | Refunds and goodwill within limits, with confirmation; fraud signals | Finance sign-off; adversarial suite green; 4 weeks of stable audit results |
| **4 Expand** | ongoing | More intents, voice channel, proactive outreach (delay notifications) | Per-intent eval gates |

Starting with **copilot mode** builds tools, policies and evaluation data with a human in control. Customer-facing automation then reuses all of it.
