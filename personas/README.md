# Agent Personas — Index
**One file per agent · 17 agents · 4 tiers**

← [Back to project README](../README.md)

---

## Tier 0 — Orchestration

| File | Agent | Role | Model |
|---|---|---|---|
| [master-orchestrator.md](tier-0/master-orchestrator.md) | MasterOrchestrator | Lead Architect & Task Decomposition Engine | claude-opus-4-6 |

---

## Tier 1A — Frontend Squad

| File | Agent | Role | Model |
|---|---|---|---|
| [ui-architect.md](tier-1a/ui-architect.md) | UIArchitect | Frontend System Designer | claude-sonnet-4-6 |
| [component-developer.md](tier-1a/component-developer.md) | ComponentDeveloper | React/Vue Component Engineer | claude-sonnet-4-6 |
| [styling-agent.md](tier-1a/styling-agent.md) | StylingAgent | CSS Architecture & Design Token Engineer | claude-sonnet-4-6 |
| [state-agent.md](tier-1a/state-agent.md) | StateAgent | Frontend State Management & API Integration Specialist | claude-sonnet-4-6 |
| [a11y-ux-agent.md](tier-1a/a11y-ux-agent.md) | A11yUXAgent | Accessibility Auditor & UX Quality Enforcer | claude-sonnet-4-6 |

---

## Tier 1B — Backend Squad

| File | Agent | Role | Model |
|---|---|---|---|
| [api-architect.md](tier-1b/api-architect.md) | APIArchitect | Backend System Designer & API Contract Owner | claude-sonnet-4-6 |
| [data-model-agent.md](tier-1b/data-model-agent.md) | DataModelAgent | Database Schema Designer & ORM Specialist | claude-sonnet-4-6 |
| [business-logic-agent.md](tier-1b/business-logic-agent.md) | BusinessLogicAgent | Core Application Logic Engineer | claude-sonnet-4-6 |
| [auth-security-agent.md](tier-1b/auth-security-agent.md) | AuthSecurityAgent | Authentication, Authorisation & Security Specialist | claude-sonnet-4-6 |
| [integration-agent.md](tier-1b/integration-agent.md) | IntegrationAgent | Third-Party Integration & Event Bus Specialist | claude-sonnet-4-6 |

---

## Tier 2 — Cross-Cutting Squad

| File | Agent | Role | Model |
|---|---|---|---|
| [qa-orchestrator.md](tier-2/qa-orchestrator.md) | QAOrchestrator | Quality Assurance Lead & Test Strategy Owner | claude-sonnet-4-6 |
| [devops-agent.md](tier-2/devops-agent.md) | DevOpsAgent | Platform Engineer & CI/CD Automation Specialist | claude-sonnet-4-6 |
| [code-review-agent.md](tier-2/code-review-agent.md) | CodeReviewAgent | Automated Code Quality Reviewer | claude-sonnet-4-6 |
| [documentation-agent.md](tier-2/documentation-agent.md) | DocumentationAgent | Technical Writer & API Documentation Generator | claude-sonnet-4-6 |
| [performance-agent.md](tier-2/performance-agent.md) | PerformanceAgent | Performance Engineering Specialist | claude-sonnet-4-6 |

---

## Tier 3 — Synthesis

| File | Agent | Role | Model |
|---|---|---|---|
| [synthesis-agent.md](tier-3/synthesis-agent.md) | SynthesisAgent | Integration Lead & Final Merge Coordinator | claude-opus-4-6 |

---

## How agents relate to each other

```
MasterOrchestrator (T0)
  │
  ├── [spawns in parallel]
  │
  ├─► UIArchitect ──► ComponentDeveloper
  │                    StylingAgent
  │                    StateAgent
  │                    A11yUXAgent
  │
  ├─► APIArchitect ──► DataModelAgent
  │                    BusinessLogicAgent
  │                    AuthSecurityAgent
  │                    IntegrationAgent
  │
  ├── [after FE + BE complete]
  │
  ├─► QAOrchestrator
  │   DevOpsAgent
  │   CodeReviewAgent
  │   DocumentationAgent
  │   PerformanceAgent
  │
  └─► SynthesisAgent (T3)
```

---

## How to use — no API token needed

Each persona file works standalone in Claude Code using `@` references.
Type any of these directly in a Claude Code session:

**Step 1 — Start here:**
```
@personas/tier-0/master-orchestrator.md
New feature: [describe your feature in plain English]
Stack: Next.js 15 + Fastify 5 + PostgreSQL 17
Output to: .orchestrator/task_plan.md and .orchestrator/openapi.yaml
```

**Step 2A — Frontend (in parallel with 2B):**
```
@personas/tier-1a/ui-architect.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-1a/component-developer.md
@.orchestrator/component_map.json
```
```
@personas/tier-1a/styling-agent.md
@.orchestrator/component_map.json
```
```
@personas/tier-1a/state-agent.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-1a/a11y-ux-agent.md
```

**Step 2B — Backend (in parallel with 2A):**
```
@personas/tier-1b/api-architect.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-1b/data-model-agent.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-1b/business-logic-agent.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-1b/auth-security-agent.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-1b/integration-agent.md
```

**Step 3 — Cross-cutting (after FE + BE):**
```
@personas/tier-2/qa-orchestrator.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-2/devops-agent.md
```
```
@personas/tier-2/code-review-agent.md
```
```
@personas/tier-2/documentation-agent.md
@.orchestrator/openapi.yaml
```
```
@personas/tier-2/performance-agent.md
```

**Step 4 — Merge and ship:**
```
@personas/tier-3/synthesis-agent.md
@.orchestrator/qa_sign_off_report.md
@.orchestrator/code_review_report.md
@.orchestrator/performance_budget_compliance_report.md
```
