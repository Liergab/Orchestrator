# Full-Stack Agentic AI Orchestrator

**Version 2026.2 · Based on Latest Production Patterns (Feb 2026)**

> A hierarchical multi-agent system that decomposes any full-stack development
> request into parallel **Frontend** and **Backend** workstreams, enforces
> quality gates, and synthesises a deployment-ready PR.

---

## How to Use — No API Token Needed

Everything works via `@` file references in Claude Code. No SDK, no API keys.

```
# 1. Start with the orchestrator
@personas/tier-0/master-orchestrator.md
New feature: user profile management with avatar upload
Stack: Next.js 15 + Fastify 5 + PostgreSQL 17

# 2. Run frontend agents (open separate Claude Code tabs)
@personas/tier-1a/ui-architect.md        @.orchestrator/openapi.yaml
@personas/tier-1a/component-developer.md @.orchestrator/component_map.json
@personas/tier-1a/styling-agent.md       @.orchestrator/component_map.json
@personas/tier-1a/state-agent.md         @.orchestrator/openapi.yaml
@personas/tier-1a/a11y-ux-agent.md

# 3. Run backend agents (parallel with frontend)
@personas/tier-1b/api-architect.md       @.orchestrator/openapi.yaml
@personas/tier-1b/data-model-agent.md    @.orchestrator/openapi.yaml
@personas/tier-1b/business-logic-agent.md @.orchestrator/openapi.yaml
@personas/tier-1b/auth-security-agent.md @.orchestrator/openapi.yaml
@personas/tier-1b/integration-agent.md

# 4. Cross-cutting (after FE + BE)
@personas/tier-2/qa-orchestrator.md      @.orchestrator/openapi.yaml
@personas/tier-2/devops-agent.md
@personas/tier-2/code-review-agent.md
@personas/tier-2/documentation-agent.md  @.orchestrator/openapi.yaml
@personas/tier-2/performance-agent.md

# 5. Merge and ship
@personas/tier-3/synthesis-agent.md
@.orchestrator/qa_sign_off_report.md
@.orchestrator/code_review_report.md
```

> Every persona file has a **"How to Invoke"** section at the bottom with
> the exact `@` command to paste into Claude Code.

---

## Files in This Repository

| File                                     | Contents                                                                                    |
| ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| [personas/](personas/README.md)          | All 17 agent personas — one file per agent, organised by tier                               |
| [patterns.md](patterns.md)               | 5 orchestration patterns with ASCII diagrams + pattern selector                             |
| [skills.md](skills.md)                   | Skill taxonomy (10 categories), MCP tool registry, anti-patterns                            |
| [architecture.md](architecture.md)       | 7-layer AI stack, parallel execution model, Git worktree layout                             |
| [frameworks.md](frameworks.md)           | Framework decision matrix, recommended composite stack, tech stack                          |
| [quickstart.md](quickstart.md)           | Ready-to-run configs — CrewAI YAML, LangGraph Python, Claude SDK TypeScript, Docker Compose |
| [express-backend.md](express-backend.md) | Express-Template backend — folder structure, all params, feature scaffolding, agent mapping |
| [ORCHESTRATOR.md](ORCHESTRATOR.md)       | Full monolithic reference (all sections in one file)                                        |

---

## System Diagram

```
╔══════════════════════════════════════════════════════════════════╗
║               MASTER ORCHESTRATOR  (claude-opus-4-6)            ║
║   Decomposes · Contracts · Delegates · Monitors · Synthesises   ║
╚══════════╦═══════════════════════════╦══════════════════════════╝
           │                           │
  ┌────────▼────────┐         ┌────────▼────────┐
  │ FRONTEND SQUAD  │         │  BACKEND SQUAD  │
  │  (Track A — FE) │         │  (Track B — BE) │
  │                 │         │                 │
  │ UIArchitect     │         │ APIArchitect    │
  │ ComponentDev    │         │ DataModelAgent  │
  │ StylingAgent    │         │ BizLogicAgent   │
  │ StateAgent      │         │ AuthSecurity    │
  │ A11yUXAgent     │         │ IntegrationAgent│
  └────────┬────────┘         └────────┬────────┘
           │                           │
  ┌────────▼───────────────────────────▼────────┐
  │              CROSS-CUTTING SQUAD            │
  │  QAOrchestrator · DevOpsAgent               │
  │  CodeReviewAgent · DocumentationAgent       │
  │  PerformanceAgent                           │
  └──────────────────────┬──────────────────────┘
                         │
  ┌──────────────────────▼──────────────────────┐
  │            SYNTHESIS AGENT                  │
  │   Merge · Resolve · Test · PR · Deploy      │
  └─────────────────────────────────────────────┘
```

---

## Agent Roster at a Glance

| Agent              | Tier | Squad         | Model             | Worktree       |
| ------------------ | ---- | ------------- | ----------------- | -------------- |
| MasterOrchestrator | T0   | Orchestration | claude-opus-4-6   | main           |
| SynthesisAgent     | T3   | Synthesis     | claude-opus-4-6   | main           |
| UIArchitect        | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    |
| ComponentDeveloper | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    |
| StylingAgent       | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    |
| StateAgent         | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    |
| A11yUXAgent        | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    |
| APIArchitect       | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    |
| DataModelAgent     | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    |
| BusinessLogicAgent | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    |
| AuthSecurityAgent  | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    |
| IntegrationAgent   | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    |
| QAOrchestrator     | T2   | CrossCutting  | claude-sonnet-4-6 | qa-worktree    |
| DevOpsAgent        | T2   | CrossCutting  | claude-sonnet-4-6 | infra-worktree |
| CodeReviewAgent    | T2   | CrossCutting  | claude-sonnet-4-6 | main           |
| DocumentationAgent | T2   | CrossCutting  | claude-sonnet-4-6 | docs-worktree  |
| PerformanceAgent   | T2   | CrossCutting  | claude-sonnet-4-6 | main           |

---

## Core Design Principles

| Principle             | Description                                                                                     |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| **Parallel-First**    | FE and BE tracks always run concurrently in separate Git worktrees                              |
| **Contract-First**    | API contract (OpenAPI/GraphQL) is generated and human-approved before any FE or BE agent starts |
| **Persona-Driven**    | Every agent has role, goal, backstory, tools, and constraints                                   |
| **MCP-Native**        | All tools exposed via Model Context Protocol servers                                            |
| **Human-in-the-Loop** | Mandatory checkpoints: contract approval → architecture review → final PR merge                 |
| **Fail-Safe**         | No agent has write access to production or `main` branch                                        |

---

## Quality Gates (Non-Negotiable)

| Gate                        | Threshold | Blocks               |
| --------------------------- | --------- | -------------------- |
| Unit test coverage          | > 80%     | Synthesis merge      |
| E2E test pass rate          | 100%      | Synthesis merge      |
| Blocking code review issues | 0         | Synthesis merge      |
| OWASP critical findings     | 0         | Synthesis merge      |
| LCP (web performance)       | < 2500 ms | Performance sign-off |
| API p95 latency             | < 200 ms  | Performance sign-off |
| JS bundle size              | < 200 kb  | Performance sign-off |

---

_See [ORCHESTRATOR.md](ORCHESTRATOR.md) for the full monolithic reference._
