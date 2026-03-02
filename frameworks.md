# Frameworks & Technology Stack
**Framework decision matrix · recommended composite stack · 2026 tech choices**

← [README](README.md) | [Architecture](architecture.md) | [Quickstart →](quickstart.md)

---

## Framework Decision Matrix

| Framework | Best For | Pattern | 2026 Maturity | Role in This Stack |
|---|---|---|---|---|
| **Claude Agent SDK + Swarm** | Claude-native full-stack teams | Parallel agent teams | High | **PRIMARY orchestration** |
| **LangGraph** | Complex stateful workflows | Graph-based state machine | High (v1.0, Oct 2025) | State layer / workflow |
| **CrewAI** | Role-based team agents | Crew / Squad hierarchical | High (450M+ workflows) | Persona definitions |
| AutoGen | Multi-agent conversation | Conversational collaboration | Medium | Niche conversational tasks |
| Semantic Kernel | .NET / Azure ecosystems | Plugin-based skill chains | High (MS production) | Azure shops only |
| ccswarm | Claude Code CLI teams | Git-worktree parallel | Medium (community) | Dev tooling |
| Amazon Bedrock AgentCore | AWS-hosted agents | Managed platform | High (GA 2026) | AWS shops only |

---

## Recommended Composite Stack

```
┌─────────────────────────────────────────────────────────────────┐
│  ORCHESTRATION LAYER                                            │
│  Claude Agent SDK (Swarm Mode) — primary coordination           │
│  LangGraph — stateful graph workflows (fan-out / fan-in)        │
│  CrewAI — persona definitions (role / goal / backstory)         │
├─────────────────────────────────────────────────────────────────┤
│  LLM LAYER                                                      │
│  Orchestrator + Synthesis → claude-opus-4-6                     │
│  All specialist agents    → claude-sonnet-4-6                   │
├─────────────────────────────────────────────────────────────────┤
│  TOOL LAYER                                                      │
│  Model Context Protocol (MCP) servers — 13 registered servers   │
├─────────────────────────────────────────────────────────────────┤
│  MEMORY LAYER                                                    │
│  Short-term state  → Redis 8                                    │
│  Long-term memory  → Qdrant (vector embeddings + RAG)           │
│  Structured data   → PostgreSQL 17                              │
├─────────────────────────────────────────────────────────────────┤
│  OBSERVABILITY                                                   │
│  LangSmith / Langfuse + OpenTelemetry + Prometheus + Sentry     │
├─────────────────────────────────────────────────────────────────┤
│  INFRASTRUCTURE                                                  │
│  Docker + Docker Compose (dev) · Kubernetes (prod)              │
│  GitHub Actions (CI/CD) · HashiCorp Vault (secrets)             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Full-Stack Technology Choices (2026)

### Frontend

| Concern | Recommended | Alternative |
|---|---|---|
| Framework | Next.js 15 | Nuxt 4 / SvelteKit 2 |
| Language | TypeScript 5.x | — |
| UI Components | shadcn/ui + Radix UI | Mantine / Chakra UI |
| Styling | Tailwind CSS 4 + CSS Variables | CSS Modules |
| Server State | TanStack Query 5 | SWR |
| Client State | Zustand 5 | Jotai |
| API Client | Auto-generated from OpenAPI (`openapi-ts`) | tRPC |
| Testing (unit) | Vitest + React Testing Library | Jest |
| Testing (E2E) | Playwright | Cypress |
| Component Docs | Storybook 8 | — |
| Visual Regression | Chromatic / Percy | — |

### Backend

| Concern | Recommended (Node.js) | Alternative (Python) |
|---|---|---|
| Runtime | Node.js 22 LTS | Python 3.13 |
| Framework | Fastify 5 | FastAPI 0.115 / Gin (Go) |
| ORM | Prisma 6 / Drizzle ORM | SQLAlchemy 2 |
| Database (primary) | PostgreSQL 17 | — |
| Database (cache) | Redis 8 | — |
| Auth | Better Auth / Auth.js | python-jose |
| Queues | BullMQ 5 | Celery / AWS SQS |
| Validation | Zod 4 | Pydantic v2 |
| API Spec | OpenAPI 3.1 | GraphQL (when needed) |
| Testing (unit) | Vitest / Jest | pytest |
| Testing (API) | Supertest | httpx |
| Load Testing | k6 | Locust |

### AI / Orchestration Layer

| Concern | Recommended | Notes |
|---|---|---|
| Orchestrator model | claude-opus-4-6 | T0 + T3 agents only |
| Specialist model | claude-sonnet-4-6 | All T1A / T1B / T2 agents |
| Orchestration framework | Claude Agent SDK (Swarm Mode) | Primary |
| Workflow state | LangGraph | Complex branching / fan-out |
| Persona definitions | CrewAI pattern | role / goal / backstory |
| Tool protocol | MCP (Model Context Protocol) | De facto standard 2026 |
| Vector DB | Qdrant | Long-term project memory |
| Session state | Redis 8 | Task-scoped shared state |
| Observability | Langfuse + OpenTelemetry | Full agent tracing |

### Infrastructure

| Concern | Recommended | Alternative |
|---|---|---|
| Containerisation | Docker + Docker Compose | Podman |
| Container orchestration | Kubernetes | Railway / Fly.io (simple) |
| FE hosting | Vercel | Cloudflare Pages |
| BE hosting | AWS ECS / GCP Cloud Run | Azure Container Apps |
| IaC | Terraform | Pulumi |
| CI/CD | GitHub Actions | GitLab CI |
| Secrets | HashiCorp Vault | AWS Secrets Manager |
| Monitoring | Grafana + Prometheus | Datadog |
| Error tracking | Sentry | — |

---

## Why Claude Agent SDK (Swarm Mode) as Primary

| Capability | Detail |
|---|---|
| Native model access | Direct access to claude-opus-4-6 and claude-sonnet-4-6 without middleware |
| Parallel agent execution | Built-in support for running agent teams concurrently |
| Tool use | First-class support for all MCP tool types |
| Token tracking | Per-agent token budgets and cost attribution |
| Structured outputs | JSON mode with schema validation built in |
| Human-in-the-loop | Native support for approval gates and clarification requests |
| Production maturity | Backed by Anthropic, production-tested at scale |

---

## Why LangGraph for State

LangGraph provides the **state machine backbone** that coordinates agent fan-out
and fan-in without requiring agents to call each other directly.

```python
# Fan-out: both squads start simultaneously after contract approval
graph.add_conditional_edges(
    "await_human_approval",
    lambda s: "parallel" if s["contract_approved"] else "regenerate",
    {
        "parallel":   ["run_fe_squad", "run_be_squad"],
        "regenerate": "generate_contract"
    }
)

# Fan-in: cross-cutting only starts when BOTH squads complete
graph.add_edge(["run_fe_squad", "run_be_squad"], "run_cross_cutting")
```

Key benefits:
- **Checkpointing** — resume from any node if an agent crashes
- **Conditional routing** — route to different agents based on state
- **Parallel branches** — native fan-out/fan-in support
- **State persistence** — full state serialisable to Redis/Postgres

---

## Why CrewAI Persona Pattern

The `role / goal / backstory` pattern from CrewAI produces significantly better
agent outputs than bare system prompts:

| Element | Purpose | Example |
|---|---|---|
| `role` | Defines the agent's professional identity | "Backend API Contract Owner" |
| `goal` | States the concrete objective for this task | "Design REST API from orchestrator contract" |
| `backstory` | Establishes domain expertise and values | "Obsessive about backward compatibility..." |

This pattern:
- Reduces hallucination by grounding agents in a consistent persona
- Produces more consistent output formats (agents stay in character)
- Makes debugging easier (you know what each agent *should* do)

---

← [Architecture](architecture.md) | [Quickstart →](quickstart.md) | [README](README.md)
