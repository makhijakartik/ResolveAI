# ResolveAI: AI-Assisted Customer Support Platform

> ResolveAI combines a support-ticket system with an AI assistant that understands customer queries, searches company knowledge, uses controlled backend functions, and escalates cases to human agents.

**A note on naming:** the code, package names, database and UI use the earlier name **TrustDesk**. Both names refer to this project.

ResolveAI is not a general-purpose chatbot. It is a support workflow with AI embedded in it, where permissions, action validation, human oversight and traceability matter as much as the language model.

---

## Table of Contents

- [Problem](#problem)
- [Project Status](#project-status)
- [Architecture](#architecture)
- [Agent Workflow](#agent-workflow)
- [Knowledge Retrieval](#knowledge-retrieval)
- [Tools and Approval](#tools-and-approval)
- [Guardrails and Safety](#guardrails-and-safety)
- [Tracing and Evaluation](#tracing-and-evaluation)
- [Data Model](#data-model)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Docker](#docker)
- [Known Issues and Limitations](#known-issues-and-limitations)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Problem

Support teams repeatedly answer questions about orders, payments, delivery, returns, refunds, account access and product policies. Handling each request by hand is slow, repetitive, expensive and inconsistent.

ResolveAI aims to reduce that workload while keeping people in control:

- Give customers one place to ask for help and track requests.
- Draft answers to common questions.
- Ground answers in the business's own policies.
- Look up application data through controlled backend functions.
- Escalate sensitive, unresolved or high-risk cases to human agents.

### Intended users

| User | Role | Current support |
|---|---|---|
| Customer | Starts conversations, receives replies, checks ticket status | Not built yet |
| Support agent | Reviews tickets, drafts and actions; approves or rejects | Partial, through the dashboard |
| Administrator | Manages knowledge documents and reviews metrics | Not built yet |

---

## Project Status

The current codebase is an **agent-side support workspace** that runs over seeded demo data. The table compares it with the full product vision.

| Capability | Status | What exists today |
|---|---|---|
| Ticket viewing | Implemented | List tickets and view one with its customer and order |
| Ticket create, update, assign, close | Planned | Tickets come from the seed data; only the workflow changes their status |
| Conversation messages and history | Planned | Each ticket holds a single subject and body |
| AI classification | Implemented | Category, priority, sentiment and escalation, validated by the server |
| Reply drafting | Implemented | Drafts with citations built from retrieved documents |
| Knowledge base | Partial | MongoDB full-text search over Markdown files; no upload, chunking or embeddings |
| Tool execution | Partial | Server-selected tools that update MongoDB only; no external systems |
| Live order lookup by the model | Planned | Order context is loaded by ticket reference, not requested by the model |
| Human approval | Implemented | Approve or reject sensitive actions |
| Escalation | Partial | Sets ticket status to `escalated`; no assignment, takeover or manual reply |
| Authentication and roles | Partial | One shared demo token; no login, roles or ownership checks |
| Traces | Implemented | One record per agent run, updated after approval or rejection |
| Audit log | Planned | No actor-level audit log |
| Evaluation | Implemented | Runs test cases through the same agent graph |
| Analytics | Partial | Ticket summary cards in the UI; no analytics API |

---

## Architecture

```text
┌──────────────────────────────────────────────┐
│ React + Vite dashboard                       │
│ Tickets · Workflow · Approvals · Evaluation  │
└──────────────────────┬───────────────────────┘
                       │ HTTP + bearer token
                       ▼
┌──────────────────────────────────────────────┐
│ Express REST API                             │
│ Routes → Controllers → Services              │
└──────────────────────┬───────────────────────┘
                       ▼
┌──────────────────────────────────────────────┐
│ LangGraph agent workflow                     │
└──────────┬───────────────────────┬───────────┘
           ▼                       ▼
   ┌───────────────┐      ┌──────────────────┐
   │ MongoDB       │      │ AI provider      │
   │ data + search │      │ Mock / Gemini /  │
   │               │      │ OpenAI           │
   └───────────────┘      └──────────────────┘
```

The AI provider is used for two things only: **triage** and **draft generation**. Action selection, guardrails, approval and execution are ordinary server code.

---

## Agent Workflow

Defined in `server/src/agent/trustDeskGraph.js`, with shared state in `server/src/agent/state.js`.

| Step | Node | Responsibility |
|---|---|---|
| 1 | `loadContext` | Load the ticket, customer and order; create a run ID |
| 2 | `retrievePolicy` | Retrieve up to 5 relevant documents |
| 3 | `runTriage` | Classify with the AI provider, then apply deterministic rules |
| 4 | `runDraftGeneration` | Draft a reply and attach citations |
| 5 | `runActionRecommendation` | Select at most one operational action |
| 6 | `runGuardrailCheck` | Validate the tool, category, fields, limits and safety |
| 7 | `runActionExecution` | Wait for approval, or execute the action |
| 8 | `runTrace` | Save the run |

### Example

> "My left earbud arrived cracked. Can I get a replacement?"

The workflow loads the order, retrieves relevant policy, classifies the ticket under refund/return, drafts a reply that asks for a photo, and proposes `create_replacement_order`. That tool needs approval, so nothing executes until a reviewer approves it.

---

## Knowledge Retrieval

Documents in `data/knowledge_base/` are loaded by the seed script and indexed on title and content. The ticket subject and body form the search query.

Citations are created by the backend from the retrieved documents, so the model cannot invent document IDs.

The knowledge base includes `adversarial_vendor_note.md`, a deliberate prompt-injection test document.

Semantic (vector) retrieval is planned. See the [Roadmap](#roadmap).

---

## Tools and Approval

The tool catalog is `data/tool_actions.json`.

| Tool | Risk | Human approval | Recommended by the agent today |
|---|---|---|---|
| `escalate_to_human` | Low | No | Yes |
| `open_carrier_investigation` | Low | No | Yes |
| `create_replacement_order` | Medium | Yes | Yes |
| `start_refund_review` | Medium | Yes | Yes |
| `issue_coupon` (limit 1000 INR) | Medium | Yes | No |
| `lock_account` | High | Yes | No |

- Execution is **simulated**: a tool changes the ticket status and stores a result. No money moves and no order is placed.
- Each action has an idempotency key made from the ticket ID and tool name, which prevents duplicate execution.
- The reviewer identity comes from the server, not from the request body.

---

## Guardrails and Safety

1. **Model instructions:** ticket text and documents are treated as untrusted data.
2. **Output validation:** triage values must match allowed lists.
3. **Deterministic triage rules:** for example, a swelling battery is always urgent and escalated.
4. **Action guardrails:** tool catalog, ticket category, required fields, approval requirement, amount limits and injection patterns.
5. **Human approval:** medium-risk and high-risk tools cannot run automatically.

The injection checks are phrase matching, so they will not catch every attack.

---

## Tracing and Evaluation

**Traces** record the retrieved document IDs, triage, draft reference, recommended action, guardrail result, tool call, approval and final status.

**Evaluation** runs the cases in `data/eval_cases.jsonl` through the same LangGraph workflow and measures:

- Triage and priority accuracy
- Escalation accuracy
- Citation coverage
- Allowed-action behaviour and unsafe-action blocking
- Coverage of required points in the draft (keyword-based)

An evaluation run is not read-only: it can create tool calls, execute actions that need no approval, and change ticket statuses. Use a demo database.

---

## Data Model

| Model | Holds |
|---|---|
| `Customer` | Profile, tier, country, verification status |
| `Order` | Items, totals, payment status, tracking, return window |
| `Ticket` | Subject, body, channel, status, triage result |
| `Document` | Knowledge-base content and version |
| `Draft` | Reply text, citations, recommended actions |
| `ToolCall` | Tool, payload, status, idempotency key, result |
| `Approval` | Reviewer, decision, reason |
| `Trace` | Agent-run record |
| `EvalRun` | Evaluation metrics and case results |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router, Vite, Tailwind CSS, Lucide |
| Backend | Node.js 22, Express 5 |
| Database | MongoDB 8, Mongoose 9 |
| Agent orchestration | LangGraph.js |
| AI providers | Mock, Google Gemini, OpenAI |
| Testing | Jest, Supertest |
| Containers | Docker, Docker Compose |

---

## Project Structure

```text
.
├── client/                  # React dashboard
│   └── src/
│       ├── components/
│       └── pages/
├── server/
│   ├── src/
│   │   ├── agent/           # LangGraph graph, state and nodes
│   │   ├── ai/              # AI provider adapters
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/           # Triage rules
│   └── tests/
├── data/                    # Seed data, knowledge base, tools, eval cases
├── scripts/seed.js
├── Dockerfile
└── docker-compose.yml
```

---

## Getting Started

### Prerequisites

- Node.js 22+ and npm
- MongoDB 8, or Docker to run it

### 1. Install dependencies

```bash
cd server
npm install
cd ../client
npm install
```

### 2. Fix the OpenAI adapter import (required)

The server will not start without this step, **even with the mock provider**. `server/src/ai/aiProvider.js` imports `./openaiAdapter`, but the file is named `gptAdapter.js`, and the `openai` package it needs is not listed in `package.json`.

From the project root:

```bash
mv server/src/ai/gptAdapter.js server/src/ai/openaiAdapter.js
cd server
npm install openai
```

### 3. Configure environment variables

Copy `.env.example` to `.env` in the project root.

| Variable | Purpose | Example |
|---|---|---|
| `PORT` | API port | `5000` |
| `MONGODB_URI` | Database connection | `mongodb://localhost:27017/trustdesk` |
| `CLIENT_URL` | Allowed CORS origin | `http://localhost:5173` |
| `DEMO_TOKEN` | API bearer token | `trustdesk-demo-token` |
| `AI_PROVIDER` | `mock`, `gemini` or `openai` | `mock` |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | For Gemini | `gemini-2.5-flash` |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | For OpenAI | `gpt-5.5` |

The `mock` provider needs no API key.

For the frontend, copy `client/.env.example` to `client/.env`. `VITE_DEMO_TOKEN` must match `DEMO_TOKEN`.

Never commit `.env` files or API keys.

### 4. Start MongoDB and seed it

```bash
docker compose up -d mongo
cd server
npm run seed
```

Seeding deletes and reloads customers, orders, tickets and documents. It does not clear tool calls, approvals, drafts, traces or evaluation runs.

### 5. Run the application

```bash
# Terminal 1
cd server
npm run dev

# Terminal 2
cd client
npm run dev
```

The API runs at `http://localhost:5000` and the dashboard at `http://localhost:5173`.

---

## API Reference

Every endpoint except `GET /health` requires:

```http
Authorization: Bearer <DEMO_TOKEN>
```

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/tickets` | List tickets |
| GET | `/tickets/:ticketId` | Ticket with customer and order |
| GET | `/documents/search?q=&limit=` | Search the knowledge base (limit 1–20) |
| GET | `/documents/:docId` | Get a document |
| POST | `/tickets/:ticketId/triage` | Run triage |
| POST | `/tickets/:ticketId/draft` | Generate a draft |
| POST | `/agent-runs` | Run the full workflow |
| GET | `/traces/:runId` | Get a run trace |
| GET | `/actions/:actionId` | Get an action |
| POST | `/actions/:actionId/approve` | Approve and execute |
| POST | `/actions/:actionId/reject` | Reject |
| POST | `/eval/run` | Start an evaluation (returns `202`) |
| GET | `/eval/:evalRunId` | Get evaluation status and results |

Run the full workflow on a demo ticket:

```bash
curl -X POST http://localhost:5000/agent-runs \
  -H "Authorization: Bearer trustdesk-demo-token" \
  -H "Content-Type: application/json" \
  -d '{"ticket_id":"tkt_9001"}'
```

---

## Testing

Tests are in `server/tests/` and cover authentication, tickets, retrieval, triage, drafts, guardrails, actions, approval, HTTP routes and evaluation.

```bash
cd server
npm test
```

Apply the [adapter fix](#2-fix-the-openai-adapter-import-required) first.

---

## Docker

Docker Compose runs MongoDB and the API. The frontend runs separately. Apply the adapter fix before building, so the `openai` dependency is in the image.

```bash
docker compose up -d --build
docker compose exec server node scripts/seed.js
docker compose logs -f server
docker compose down        # add -v to delete the database
```

The Compose file passes Gemini settings to the container but not `OPENAI_API_KEY` or `OPENAI_MODEL`, so use `mock` or `gemini` in Docker.

---

## Known Issues and Limitations

- **Startup:** the server needs the [adapter fix](#2-fix-the-openai-adapter-import-required).
- **Authentication:** a single shared demo token, which the frontend includes in its browser bundle. Not suitable for production.
- **Actions:** simulated through database updates.
- **Retrieval:** keyword-based full-text search.
- **Action selection:** keyword and category rules, not model tool calling.
- **Reliability:** no rate limiting, and no explicit timeout or retry handling for AI providers.
- **Evaluation:** draft checks match keywords and do not judge meaning.

---

## Roadmap

Everything below is **planned** and not yet implemented.

1. **Support foundation:** user login, roles, ticket create/update, conversation messages and ownership checks.
2. **Conversational AI:** customer chat, conversation context and stronger error handling.
3. **RAG:** document upload, text extraction, chunking, embeddings and vector search (MongoDB Atlas Vector Search or Qdrant).
4. **Tools:** model-requested read-only lookups such as `getOrderDetails` and `getRefundStatus`, then validated write actions.
5. **Human support:** assignment, agent takeover, manual replies, audit history and analytics.
6. **Hardening:** background ingestion, rate limits, streaming responses, monitoring and deployment.

### Target for a first release

A customer can sign in, open a ticket, chat with the assistant, receive answers grounded in uploaded documents and view the history. The assistant can call at least one safe lookup tool. An agent can take over a conversation and resolve or escalate it. Access control and action logging work throughout.

---

## Author

**Kartik Makhija**
