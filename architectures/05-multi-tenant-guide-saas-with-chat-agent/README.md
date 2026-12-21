# 05 · Self-Serve Multi-Tenant Guide SaaS with a Grounded Chat Agent

> A SaaS where small businesses build and publish their own mobile guest guide from a template, with no onboarding call, and every guide gets a chat agent that answers guests 24/7 in their language using **only that guide's content**. One Postgres database serves all tenants; row-level security keeps them apart.

| | |
|---|---|
| **Domain** | Hospitality SaaS (holiday apartments, small hotels); applies to any "one public mini-site per customer" product |
| **Patterns** | Shared-schema multi-tenancy with RLS, template-based self-service, content blocks with translations, server-side agent grounded on tenant data, access-code-gated secrets, Edge Functions as the only path to third-party APIs, scheduled data retention |
| **Complexity** | Medium |
| **Builds on** | Supabase (Postgres, Auth, Storage, Edge Functions, pg_cron), an LLM API, a translation API, a payment provider, a static host with edge functions |
| **Status** | **Built and running.** Welcomehub ([welcomehub.io](https://welcomehub.io)), live since 10/2025 with ~70 published guides, designed and built solo. Sections marked *(recommended)* describe the target design where the running system is still simpler. |

---

## 1. Context

Hosts of holiday apartments and small hotels answer the same questions for every stay: WiFi password, door code, check-in time, parking, where to eat, how to get a taxi. They answer on WhatsApp, at night, in several languages. Printed binders go out of date. Agencies sell custom guest websites, but every new customer means an onboarding call and manual setup, which doesn't scale for a small operator.

**Goal:**
- A host signs up, picks a template and publishes a working guide **without talking to anyone**
- Guests open the guide from a link or QR code, without an app or account, and get answers in their language
- Private details (door codes, WiFi) are visible only to actual guests
- A chat agent answers questions from the guide's own content, and points to the right part of the guide, a booking, or the host
- The guide can sell: tours, products, transfers and rides booked from inside the guide

## 2. Discovery questions

| Area | Questions |
|------|-----------|
| **Hosts** | How many properties per host? Who edits: the owner, a cleaner, an agency managing many owners? |
| **Content** | Which information is the same for every property in a region (attractions, events, customs) and which is property-specific? |
| **Guests** | Which languages? Do guests have an account anywhere, or only a booking confirmation? How do they receive the link? |
| **Secrets** | Which information must only guests see? How is "being a guest" proven without accounts? |
| **Agent** | What should it never do (invent places, promise things the host didn't offer)? When should it hand over to the host? |
| **Money** | Subscription per property, per host, or commission on sales? Who pays for LLM usage? |
| **Compliance** | Which personal data is collected (inquiries, check-ins)? Retention requirements? Hosting region? |

## 3. Requirements

### Functional
- **F1** Host self-service: sign up, create a property from a template, edit content blocks, upload images, publish under a readable URL
- **F2** Shared editing: an owner can grant edit access to co-hosts or an agency partner
- **F3** Multilingual content: hosts write once; translations are generated and editable
- **F4** Secure blocks (door codes, WiFi) visible only after entering the stay's access code
- **F5** Chat agent per guide: answers from that guide's blocks, recommendations, products and shared regional content, in the guest's language, streaming
- **F6** Commerce: tours and products with prices; inquiries and bookings; ride requests to a dispatch backend
- **F7** Regional content maintained once and shown in every guide in that region
- **F8** Installable as a PWA per guide; link previews show the property's name and image
- **F9** Subscriptions and entitlements for hosts and partners
- **F10** Personal data in inquiries, reservations and check-ins anonymized after the retention period

### Non-functional

| Attribute | Target | Notes |
|-----------|--------|-------|
| Onboarding | Zero manual steps by the operator | The constraint that makes a one-person SaaS possible |
| Tenant isolation | A host can never read or change another host's data | Enforced in Postgres (RLS), not in the frontend |
| Secrets in guides | Never sent to the browser or the LLM before the access code is verified | |
| Chat latency | First token within ~2 s | Streaming; small, fast model |
| Chat grounding | No recommendations outside the guide's data | Prompt rules plus limited context |
| Cost | LLM cost per guide predictable and small relative to the subscription | Small model, capped history, capped context |
| Availability | Guides readable when the agent or a third-party API is down | The agent is an add-on, not the guide |

## 4. Architecture

```mermaid
flowchart LR
    subgraph USERS["Users"]
        HOST["Host / co-host / partner<br/>(authenticated)"]
        GUEST["Guest<br/>(anonymous, link or QR)"]
    end

    subgraph EDGE["Static host + edge"]
        SPA["React SPA + PWA<br/>editor and guest guide"]
        META["Edge function<br/>per-guide meta tags, manifest"]
    end

    subgraph SB["Supabase"]
        AUTH["Auth"]
        DB[("Postgres<br/>tenants · blocks · translations<br/>RLS on every table")]
        ST[("Storage<br/>per-property folders")]
        subgraph EF["Edge Functions"]
            CHAT["chat agent"]
            CODE["verify access code"]
            TR["translate content"]
            PAY["checkout + webhook"]
            FORM["inquiries · bookings<br/>bot check"]
        end
        CRON["pg_cron<br/>retention, cleanup, analytics"]
    end

    LLM["LLM API"]
    TAPI["Translation API"]
    PSP["Payment provider"]
    RIDE["Ride dispatch<br/>(sibling product)"]

    HOST --> SPA
    GUEST --> META --> SPA
    SPA --> AUTH
    SPA -- "publishable key, RLS" --> DB
    SPA --> ST
    SPA --> CHAT & CODE & FORM
    HOST --> PAY
    CHAT -- "reads public guide content" --> DB
    CHAT --> LLM
    TR --> TAPI
    TR --> DB
    PAY <--> PSP
    PAY --> DB
    FORM --> DB
    FORM --> RIDE
    CRON --> DB
```

### Components

**SPA and PWA.** One React/TypeScript single-page app holds both the host editor and the guest guide. Each guide gets its own web app manifest (name, icons, start URL) generated by an Edge Function, so guests can add *that* guide to their home screen. A service worker caches the guide for weak hotel WiFi. The app is deployed from Git to a static host.

**Edge meta tags.** Shared links in WhatsApp or email need the property's name and image in the preview, which a client-rendered SPA can't provide. An edge function on the static host intercepts guide URLs and injects per-guide Open Graph tags from the database before the SPA loads.

**Postgres as the tenant boundary.** All tenants share one schema. `properties` is the tenant root; every tenant table references it, and RLS policies resolve access through it ([ADR-0001](adr/0001-shared-schema-multi-tenancy-with-rls.md)). Hosts use the publishable key with their own session; the database decides what they see.

**Content blocks with translations.** A guide is an ordered set of **information blocks** (check-in, house rules, WiFi, parking, …) with one row per language in a translations table. New properties are seeded from **default block templates**, with essential blocks preselected per property type, so a host starts from a finished guide and edits rather than writes. Recommendations, products and tours follow the same block-plus-translation pattern.

**Regional content.** Attractions, cultural tips and events are stored once per region with their own translations. A guide's region is derived from its coordinates, so every guide in a city shows the same maintained regional content without hosts copying it.

**Access-code-gated secure blocks.** Blocks marked `is_secure` (door codes, WiFi, key box) are hidden from anonymous reads by an RLS policy. The guest enters the stay's access code; an Edge Function verifies it server-side and returns the secure content. The code itself is never readable through the public API *(recommended: expose public property fields through a view that excludes the access code, and grant anonymous users only that view)*.

**Chat agent.** A stateless Edge Function ([ADR-0002](adr/0002-context-stuffing-instead-of-vector-search.md), [ADR-0003](adr/0003-agent-reads-with-public-privileges.md)):
1. Receives the guide slug, the guest's language and the recent messages
2. Loads that guide's public content in the canonical language: up to 15 information blocks (summarized to one line each), 7 recommendations, 20 products and tours, plus up to 3 regional tips, events and attractions
3. Builds a system prompt: concierge persona, the compact guide context, rules ("only recommend from these lists", "never invent tours"), and intent routing ("WiFi password?" → point to the Info tab; "WiFi not working?" → troubleshooting, then contact buttons for the host)
4. Sends the system prompt plus **the last 8 messages** to a small, fast model and **streams** the answer back as server-sent events
5. The UI shows context-aware action buttons (book, contact host, open tab) next to the answer

Content is stored in one canonical language and the model answers in the guest's language, so the agent works in every language without per-language prompts.

**Translation pipeline.** When a host saves a block, an Edge Function sends it to a translation API and stores the results in the translations table. *(Recommended: flag rows a host has corrected by hand so a later re-translation doesn't overwrite them.)*

**Commerce and rides.** Tours and products have prices and types (bookable vs. purchasable). Inquiries, reservations and ride requests go through Edge Functions with bot protection and validation. Ride requests are handed to a ride-hailing dispatch backend, a sibling product on the same Supabase backend.

**Subscriptions.** A payment provider's hosted checkout and customer portal handle money. A webhook Edge Function verifies the provider's signature and writes subscription state; entitlements (for example, which property types a host may create) are checked by SQL functions, so the database enforces what the plan allows.

**Scheduled jobs.** `pg_cron` and scheduled functions run data retention (personal data in inquiries and reservations anonymized after 12 months, notification contents after 30 days, keeping non-personal fields for statistics), cleanup of expired forms and old analytics, refresh of analytics summaries every 8 hours, and daily check-in reminders.

## 5. Data model

```mermaid
erDiagram
    PROFILE ||--o{ PROPERTY : owns
    PROPERTY ||--o{ PROPERTY_SHARED_ACCESS : "shared with"
    PROPERTY ||--o{ INFORMATION_BLOCK : has
    INFORMATION_BLOCK ||--|{ BLOCK_TRANSLATION : "translated as"
    PROPERTY ||--o{ RECOMMENDATION : has
    PROPERTY ||--o{ PRODUCT : sells
    PRODUCT ||--|{ PRODUCT_TRANSLATION : "translated as"
    PROPERTY ||--o{ PROPERTY_IMAGE : has
    PROPERTY ||--o{ INQUIRY : receives
    LANGUAGE ||--o{ BLOCK_TRANSLATION : in
    DEFAULT_BLOCK_TEMPLATE ||--o{ INFORMATION_BLOCK : seeds
    REGION ||--o{ REGIONAL_CONTENT : has
    PARTNER ||--o{ PROPERTY : manages

    PROFILE {
        uuid id
        text display_name
    }
    PROPERTY {
        uuid id
        uuid profile_id
        uuid partner_id
        text slug
        text property_type
        text access_code
        numeric latitude
        numeric longitude
    }
    PROPERTY_SHARED_ACCESS {
        uuid property_id
        uuid user_id
        text role
    }
    INFORMATION_BLOCK {
        uuid id
        uuid property_id
        text block_type
        bool is_secure
        int display_order
    }
    BLOCK_TRANSLATION {
        uuid block_id
        int language_id
        text title
        text content
    }
    PRODUCT {
        uuid id
        uuid property_id
        text product_type
        numeric price
    }
    INQUIRY {
        uuid id
        uuid property_id
        text guest_name
        text message
        timestamptz created_at
    }
```

The core of tenant isolation is a helper function and policies that resolve every child row through its property (simplified):

```sql
-- Who may edit a property: owner, a co-host it was shared with, its managing partner, or an admin.
create function public.user_has_property_edit_access(_property_id uuid)
returns boolean language sql stable security definer set search_path = public as $$
  select exists (select 1 from properties p
                 where p.id = _property_id
                   and (p.profile_id = auth.uid()
                        or exists (select 1 from property_shared_access s
                                   where s.property_id = p.id and s.user_id = auth.uid())
                        or p.partner_id in (select id from partner_profiles where user_id = auth.uid())))
         or public.has_role(auth.uid(), 'admin');
$$;

-- Hosts manage blocks of properties they may edit.
create policy "editors manage blocks" on information_blocks for all to authenticated
  using (public.user_has_property_edit_access(property_id))
  with check (public.user_has_property_edit_access(property_id));

-- Guests read translations of non-secure blocks only.
create policy "public reads non-secure block content" on block_translations for select to anon, authenticated
  using (exists (select 1 from information_blocks ib
                 where ib.id = block_translations.block_id and ib.is_secure = false));
```

## 6. Key flows

### Host goes live without onboarding

```mermaid
sequenceDiagram
    actor H as Host
    participant A as SPA
    participant DB as Postgres (RLS)
    participant TR as Translate function
    participant P as Payment provider

    H->>A: Sign up (Supabase Auth)
    H->>A: Create property, choose type
    A->>DB: Insert property (profile_id = auth.uid())
    A->>DB: Seed blocks from default templates for this type
    H->>A: Edit blocks, add photos, WiFi, door code (secure)
    A->>DB: Save canonical text
    A->>TR: Translate changed blocks
    TR->>DB: Upsert translations
    H->>A: Publish, choose plan
    A->>P: Hosted checkout
    P-->>DB: Webhook → subscription active (signature verified)
    A-->>H: Guide URL + QR code
```

### Guest asks the agent

```mermaid
sequenceDiagram
    actor G as Guest
    participant A as Guide (SPA)
    participant C as Chat function
    participant DB as Postgres
    participant M as LLM API

    G->>A: "Where can we eat fish nearby?" (in German)
    A->>C: slug, language = de, last 8 messages
    C->>DB: Load public blocks, recommendations, products, regional content
    C->>C: Build compact context + rules (static prefix first)
    C->>M: System prompt + messages, stream
    M-->>C: Tokens
    C-->>A: Server-sent events
    A-->>G: Answer in German + "Show on map" / "Contact host" buttons
```

## 7. Design decisions

| Decision | Summary | ADR |
|----------|---------|-----|
| Shared schema, tenant = property, isolation by RLS | One database and one migration history for all tenants; Postgres enforces isolation | [0001](adr/0001-shared-schema-multi-tenancy-with-rls.md) |
| Context stuffing instead of vector search | A guide is small; loading it whole is simpler, cheaper and more accurate than retrieval | [0002](adr/0002-context-stuffing-instead-of-vector-search.md) |
| The agent reads with public privileges | The agent can only see what an anonymous guest can see, so a bug can't leak secure blocks | [0003](adr/0003-agent-reads-with-public-privileges.md) |

## 8. Security

| Concern | Control |
|---------|---------|
| **Tenant isolation** | RLS on every table; access resolved through `properties` with `security definer` helpers that have a fixed `search_path`; `EXECUTE` revoked from roles that don't need it |
| **Guest secrets** | Secure blocks excluded from anonymous reads by policy; access code verified in an Edge Function; the code itself excluded from every public view *(recommended)* |
| **Keys** | Only the publishable key in the browser. Service-role key, LLM, translation, payment and maps keys live in Edge Function secrets. Map keys that must reach the browser are fetched from a function *(recommended: also restrict them by HTTP referrer at the provider)* |
| **Public endpoints** | Forms and bookings verify a bot-protection token server-side and validate input length and format; the chat endpoint is public by design and needs per-guide and per-IP rate limits and a daily token budget *(recommended)* |
| **Prompt injection** | The agent has **no tools and no write access**: the worst case is a wrong answer, not an action. Context contains only public content. Rules forbid recommending anything outside the supplied lists |
| **Payments** | Hosted checkout; webhook signature verified; subscription state written only by the webhook function |
| **Logging** | A frontend logger that is silent in production; written rules on what never to log (tokens, keys, emails, phone numbers, full user objects) |
| **Personal data** | Retention policy: inquiries and reservations anonymized after 12 months by scheduled jobs; analytics keep only non-personal fields; account deletion through an authenticated function |

## 9. Environments and ALM

| Environment | What | How it's used |
|-------------|------|---------------|
| Local | Supabase CLI stack + Vite dev server | Feature work, migration authoring |
| Preview *(recommended)* | Supabase preview branch per pull request + static-host deploy preview pointing at it | Review with synthetic seed data |
| Production | Supabase project + static host | Deployed from `main` |

- The schema lives in versioned SQL migrations (several hundred so far); Edge Functions are in the same repository.
- Frontend deploys from Git to the static host on every merge.
- Per-function JWT verification is configured in `config.toml`: authenticated for host actions (account deletion, content duplication, customer portal), public for guest-facing functions that do their own validation.
- *(Recommended)* Run RLS tests (pgTAP) in CI: for each table, assert what `anon`, a host, another host and a co-host can read and write.

## 10. Observability

| Signal | Source | Used for |
|--------|--------|----------|
| Guide usage | Analytics events per guide (views per tab, language), summarized every 8 hours | Host dashboards; which content guests actually use |
| Function health | Edge Function logs and status codes; provider errors mapped to clear codes (rate limit, billing, auth) | Alerting, support |
| Compliance | Views that report how many records are due for or past anonymization | Proving the retention job works |
| Agent quality *(recommended)* | Per conversation: guide, language, model, tokens in and out, latency, thumbs up/down; message text only with consent or sampled and redacted | Cost per guide, quality review, prompt changes |

## 11. Cost model

```
monthly cost ≈ Supabase plan + compute (one project for all tenants)
             + static hosting
             + LLM: conversations × turns × (system prompt + ≤ 8 messages + answer) tokens
             + translation API: characters translated on content changes (not on reads)
             + payment provider fees (per transaction)
```

| Lever | Effect |
|-------|--------|
| Shared schema | Adding a tenant costs rows, not a project; infrastructure cost is nearly flat per guide |
| Translate on write, not on read | Guest reads cost nothing extra; the model translates chat answers on the fly |
| Small model, capped history (8 messages), capped context (summaries, item limits) | Keeps tokens per turn bounded regardless of guide size |
| Static content first, guest messages last | Lets the provider's automatic prompt caching reuse the per-guide prefix across turns |
| Agent is optional per plan *(recommended)* | Ties LLM cost to revenue; free tiers get the guide without chat |

## 12. Failure modes

| Failure | How we notice | Mitigation |
|---------|---------------|------------|
| LLM provider down or rate-limited | Function returns mapped error codes | Guide stays fully usable; chat shows "try again" and the host contact buttons |
| Agent recommends something not in the guide | Guest or host feedback, sampled review | Rules in prompt, limited context, temperature tuned; *(recommended)* eval set of typical guest questions per region run on every prompt change |
| Abuse of the public chat endpoint (cost) | Token spend per guide per day | Rate limits and daily budget per guide *(recommended)*; provider-side spend limit |
| RLS mistake exposes another tenant's data | RLS tests in CI *(recommended)*, Supabase Security Advisor | Policies through shared helper functions, not copy-pasted conditions |
| Translation API fails | Function errors | Canonical text shown; translation retried on next save |
| Payment webhook missed | Subscription state differs from provider | Recovery function that re-syncs a purchase; *(recommended)* idempotent handler keyed on the provider's event ID |
| Retention job silently stops | Compliance views show records past due | Alert on overdue count > 0 |

## 13. Trade-offs, and what I'd change

- **One Supabase project for two products.** The guide SaaS and the ride-hailing backend share a project, which made ride booking from guides trivial and keeps one bill. It also means one blast radius, one connection pool and one migration history for two products with different load patterns. With more traffic I would split them and connect through a narrow API.
- **Service role in Edge Functions.** The running agent uses the service-role client with explicit filters for non-secure content. That works but relies on every query having the right filter. Reading with public privileges ([ADR-0003](adr/0003-agent-reads-with-public-privileges.md)) removes that class of bug and is the next change.
- **Context stuffing has a ceiling.** It works because a guide is a few thousand tokens. A hotel group with hundreds of pages per property would need retrieval.
- **Stateless chat.** No conversation storage means no personal data to protect and nothing to delete, but also no learning from past conversations. Storing anonymized metrics (not text) is the middle ground.
- **Self-service everything.** No onboarding call keeps the operation one-person sized; the cost is that template quality *is* the product. Templates and defaults get more attention than features.

## 14. How to adapt

| If you are building… | Keep | Change |
|----------------------|------|--------|
| **Restaurant menus, event microsites, real-estate listings** | Tenant = the public entity; blocks + translations; templates; edge meta tags; agent grounded on the entity | Block types and templates; secure content may not exist |
| **Internal knowledge mini-sites per team** | RLS through a root entity, agent with reader privileges | Auth for readers too (SSO); retrieval if content is large |
| **B2B with large tenants** | RLS helpers, templates | Consider schema- or project-per-tenant for the largest customers (noisy neighbours, data residency), vector search for large content |
| **Another stack** | All of the above | Supabase → any Postgres with RLS + an API layer; Edge Functions → serverless functions; pg_cron → a scheduler |

| Capability | Supabase (as built) | Alternatives |
|------------|---------------------|--------------|
| Database + tenant isolation | Postgres with RLS | Postgres with RLS on Neon, RDS, Azure Database for PostgreSQL + PostgREST or an API layer |
| Auth | Supabase Auth | Entra External ID, Cognito, Auth0, Clerk |
| Server functions | Edge Functions (Deno) | Cloudflare Workers, Azure Functions, AWS Lambda |
| Files | Supabase Storage with folder policies | S3, Azure Blob with SAS tokens |
| Scheduling | pg_cron | Cloud schedulers, Azure Logic Apps, n8n |
| LLM | LLM API from an Edge Function | Azure AI Foundry, Bedrock, Vertex AI, behind an LLM gateway (see [foundations](../../docs/foundations.md)) |
