# n8n-blueprints

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-self--hosted-EA4B71.svg?logo=n8n&logoColor=white)](https://n8n.io)
[![Target: LATAM SMBs](https://img.shields.io/badge/target-LATAM%20SMBs-16a34a.svg)]()
[![AI Stack](https://img.shields.io/badge/companion-ai--stack--do-8A2BE2.svg)](https://github.com/numoru-ia/ai-stack-do)

> **Importable n8n self-hosted workflows for Spanish-speaking SMBs.** Each blueprint is a single `flow.json` that drops into your n8n instance, wires into Ollama + Qdrant + (optionally) LiteLLM + Langfuse on the same droplet, and is production-ready after ~2 hours of adaptation.

Companion article: [n8n blueprint para inmobiliaria](https://numoru.com/en/contributions/n8n-blueprint-inmobiliaria).

---

## Why

Most generic n8n templates are English-first and assume a SaaS-heavy stack (OpenAI + Pinecone + Zapier). `n8n-blueprints` is the opposite: **Spanish-first prompts**, **self-hosted everything**, and priced for a 10 USD droplet rather than 300 USD/month of vendor bills. Every blueprint is meant to run alongside the services provisioned by [`ai-stack-do`](https://github.com/numoru-ia/ai-stack-do) (Qdrant + Langfuse + LiteLLM + Ollama + Redis on a single Digital Ocean VM).

---

## Blueprint catalog

| Vertical | Path | Status | Core nodes | Integrations | Suggested ticket |
|---|---|---|---|---|---|
| Real estate (inmobiliaria) | [`inmobiliaria/`](inmobiliaria/) | ✅ Shipped | `n8n-nodes-base.webhook`, `@n8n/n8n-nodes-langchain.agent`, `n8n-nodes-base.switch` | WhatsApp Business, Qdrant, Ollama | USD 4–8k setup + 400–700 / mo |
| Dental clinic | `dental/` | 🛣️ Planned | — | WhatsApp, Google Calendar, Twilio | — |
| Law firm | `legal/` | 🛣️ Planned | — | Gmail, DocuSign, Qdrant | — |
| Coaching | `coaching/` | 🛣️ Planned | — | Stripe, Calendly, Notion | — |
| Automotive dealership | `automotriz/` | 🛣️ Planned | — | WhatsApp, Facebook Lead Ads, CRM | — |

Want a new vertical? Open an issue describing the use case, triggers, and integrations — PRs that follow the `inmobiliaria/` layout are welcome.

---

## The `inmobiliaria/` blueprint in detail

A mid-size real-estate agency receives WhatsApp leads on a public number. The blueprint routes every inbound message to one of four intents — `search`, `price`, `schedule`, `contact_agent` — via a LiteLLM-proxied Claude Haiku call, then hands off to the appropriate downstream branch.

### Flow graph (from `inmobiliaria/flow.json`)

```mermaid
flowchart LR
    WA[Webhook WA<br/>n8n-nodes-base.webhook<br/>POST /wa-inbound] --> Router[Intent Router<br/>@n8n/n8n-nodes-langchain.agent<br/>litellm/claude-haiku, temp 0]
    Router --> Switch{Intent Switch<br/>n8n-nodes-base.switch}
    Switch -->|search| S1[Qdrant similarity<br/>collection: properties]
    Switch -->|price| S2[Price lookup<br/>PMS / Sheets]
    Switch -->|schedule| S3[Calendar slot finder]
    Switch -->|contact_agent| S4[Notify agent on Slack]
    S1 & S2 & S3 & S4 --> Reply[WhatsApp reply]

    style Router fill:#fef3c7,stroke:#d97706
    style Switch fill:#dbeafe,stroke:#2563eb
```

### Companion flows (from `inmobiliaria/README.md`)

| Flow | Trigger | Purpose |
|---|---|---|
| `wa-inbound` | Webhook POST | Inbound WhatsApp → intent router → branch |
| `listings-indexer` | Cron every 30 min | Read new listings, generate descriptions with Ollama, upsert to Qdrant |
| `weekly-recalification` | Cron Sun 22:00 | Score leads hot/warm/cold and trigger sequences |

### Qdrant schema for the `properties` collection

```python
vectors_config = {"size": 1024, "distance": "COSINE"}
payload_fields = ["title", "description", "city", "bedrooms",
                  "bathrooms", "price", "url", "images", "indexed_at"]
```

---

## Import into n8n

```mermaid
flowchart LR
    Repo[git clone numoru-ia/n8n-blueprints] --> Pick[Choose vertical<br/>e.g. inmobiliaria/flow.json]
    Pick --> UI[n8n UI → Workflows → Import]
    UI --> Creds[Create credentials:<br/>WhatsApp Business · Qdrant · Ollama · LiteLLM]
    Creds --> Adapt[Adapt prompts/*.txt<br/>to your tone]
    Adapt --> Activate[Activate workflow]
    Activate --> Live[Public webhook live]

    style Repo fill:#f3f4f6,stroke:#6b7280
    style Live fill:#dcfce7,stroke:#16a34a
```

### CLI alternative

```bash
# one-shot import via the n8n CLI (inside the container)
n8n import:workflow --input=inmobiliaria/flow.json
```

### UI alternative

1. Open your self-hosted n8n (part of [`ai-stack-do`](https://github.com/numoru-ia/ai-stack-do)).
2. **Workflows → Import from File → `<vertical>/flow.json`**.
3. Open each credential-bearing node and map it to your credentials.
4. Paste prompts from `<vertical>/prompts/*.txt` into the relevant nodes.
5. Toggle **Active**.

---

## Workflow execution — state diagram

```mermaid
stateDiagram-v2
    [*] --> Idle: workflow active
    Idle --> Triggered: webhook hit / cron fired
    Triggered --> Running: execute node chain
    Running --> NodeError: any node throws
    NodeError --> Retry: retry policy kicks in
    Retry --> Running: up to maxTries
    Retry --> Failed: all retries exhausted
    Running --> Success: final node returns
    Success --> Idle
    Failed --> Idle: error workflow notified
```

## One WhatsApp turn — sequence

```mermaid
sequenceDiagram
    autonumber
    participant WA as WhatsApp Business Cloud
    participant N8N as n8n (Webhook WA)
    participant Router as Intent Router<br/>(litellm/claude-haiku)
    participant Switch as Intent Switch
    participant Qd as Qdrant (properties)
    participant Ollama as Ollama (description)
    participant User as End user

    User->>WA: "Busco depto 2 recámaras en Polanco"
    WA->>N8N: POST /wa-inbound {message}
    N8N->>Router: text = message, system = intent_router.txt
    Router-->>N8N: "search"
    N8N->>Switch: route by intent
    Switch->>Qd: similarity search (collection=properties, top_k=5)
    Qd-->>Switch: 5 matching listings
    Switch->>Ollama: summarize top result (optional)
    Ollama-->>Switch: human-readable answer
    Switch-->>N8N: reply payload
    N8N-->>WA: outbound WhatsApp message
    WA-->>User: listing suggestions
```

---

## Credentials / env vars

| Credential in n8n | What it's for | Env var template |
|---|---|---|
| **WhatsApp Business Cloud** | Receive inbound messages, send replies | `WA_PHONE_NUMBER_ID`, `WA_TOKEN` |
| **Qdrant HTTP API** | Vector search over the `properties` collection | `QDRANT_URL`, `QDRANT_API_KEY` |
| **Ollama HTTP** | Generate listing descriptions | `OLLAMA_BASE_URL` (default `http://ollama:11434`) |
| **LiteLLM** (OpenAI-compatible) | Route LLM calls to `claude-haiku`, `claude-sonnet`, local Llama, etc. | `LITELLM_BASE_URL`, `LITELLM_MASTER_KEY` |
| **Langfuse** (optional) | Trace each execution for eval / regression | `LANGFUSE_HOST`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` |
| **Slack / Email** (optional) | Operator notifications for `contact_agent` intent | standard n8n credential |

---

## Economics (inmobiliaria)

| Concept | USD / month |
|---|---|
| Droplet (shared with `ai-stack-do`, pro-rata) | 10 |
| WhatsApp Business Cloud (750 outbound convs) | 30 |
| Embeddings | 5 |
| **Marginal cost** | **~45** |

Ollama runs locally on the same droplet → zero $/listing for descriptions.

---

## Best practices

- **Keep prompts in `prompts/*.txt`**, not inside nodes — easier to diff in PRs.
- **Pin model names in the agent node** (`litellm/claude-haiku`), don't let them drift.
- **Route through LiteLLM** so swapping models is a one-line change.
- **Emit Langfuse traces** by wiring the HTTP Request node after every LLM call — lets you evaluate regressions before shipping.
- **Run n8n behind nginx + HTTP basic auth** on the ai-stack-do droplet; never expose the raw port.
- **Version control your flows** — export to `flow.json`, commit, review, reimport.

## Roadmap

- [ ] Ship `dental/`, `legal/`, `coaching/`, `automotriz/` blueprints.
- [ ] Shared helper sub-workflow: Langfuse trace emitter.
- [ ] Shared helper sub-workflow: Qdrant tenant-aware query.
- [ ] CI check that `flow.json` validates against a JSON schema.

## License

Apache 2.0 — see [LICENSE](LICENSE).
