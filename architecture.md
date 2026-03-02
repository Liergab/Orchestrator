# Architecture
**Running the orchestrator using Claude Code + @md file references — no API tokens needed**

← [README](README.md) | [Skills](skills.md) | [Frameworks →](frameworks.md)

> **No API tokens needed.** Claude Code IS the orchestrator. The MD files in
> `personas/` are your agent definitions. You call them with `@` references
> inside Claude Code. No SDK, no backend, no billing beyond what you already have.

---

## 1. How It Works

```
You (human)
    │
    │  Type into Claude Code:
    │  "@personas/tier-0/master-orchestrator.md  build a user auth system"
    │
    ▼
Claude Code
    │  Reads the @md file → adopts the persona + follows its instructions
    │  Uses built-in tools (Read, Write, Edit, Bash, Glob, Grep)
    │  as the agent's "skills"
    │
    ▼
Real files written to your project
(components, services, tests, Dockerfiles, CI/CD...)
```

---

## 2. Two Ways to Call a Persona MD File

### Option A — @ Reference in Chat (one agent per conversation)

Type `@` followed by the file path directly in your Claude Code prompt:

```
@personas/tier-0/master-orchestrator.md

New task: Build a user registration and login system with JWT auth,
protected routes, and a profile page.
```

Claude Code reads the persona file, adopts the role, and executes.

---

### Option B — CLAUDE.md (persistent persona for an entire session)

Copy a persona file to `CLAUDE.md` at your project root. Claude Code reads
it automatically on every message in the session.

```bash
# Work as BusinessLogicAgent for this session:
cp personas/tier-1b/business-logic-agent.md CLAUDE.md

# Work as ComponentDeveloper for this session:
cp personas/tier-1a/component-developer.md CLAUDE.md
```

---

## 3. Full Orchestration — Step by Step

Each step is a **separate Claude Code conversation**. No API tokens. No cost
beyond your existing Claude Code subscription.

### Step 1 — Master Orchestrator (you do this once per feature)

Open Claude Code and type:

```
@personas/tier-0/master-orchestrator.md
@.orchestrator/openapi.yaml   ← (if updating an existing contract)

New feature: [describe in plain English]

Stack: [e.g. Next.js 15 + Fastify 5 + PostgreSQL 17]

Acceptance criteria:
1. [criterion]
2. [criterion]

Please:
1. Decompose into FE and BE subtasks → write .orchestrator/task_plan.md
2. Generate the OpenAPI contract    → write .orchestrator/openapi.yaml
```

You review `.orchestrator/openapi.yaml` and approve it before moving on.

---

### Step 2 — Frontend Squad (run each in a separate tab)

```
Tab 1 — UIArchitect
─────────────────────────────────────────────
@personas/tier-1a/ui-architect.md
@.orchestrator/openapi.yaml

Generate the component hierarchy and TypeScript prop interfaces.
Write output to .orchestrator/component_map.json


Tab 2 — ComponentDeveloper
─────────────────────────────────────────────
@personas/tier-1a/component-developer.md
@.orchestrator/component_map.json
@.orchestrator/openapi.yaml

Implement all components in component_map.json.
Write to src/components/


Tab 3 — StateAgent
─────────────────────────────────────────────
@personas/tier-1a/state-agent.md
@.orchestrator/openapi.yaml

Generate typed API client + TanStack Query hooks.
Write to src/lib/api/ and src/hooks/


Tab 4 — StylingAgent
─────────────────────────────────────────────
@personas/tier-1a/styling-agent.md

Apply Tailwind + design tokens to all components in src/components/


Tab 5 — A11yUXAgent
─────────────────────────────────────────────
@personas/tier-1a/a11y-ux-agent.md

Audit all components in src/components/ for WCAG 2.2 AA.
Write report to .orchestrator/reports/a11y_audit.md
```

---

### Step 3 — Backend Squad (run in parallel with Step 2)

```
Tab 6 — APIArchitect
─────────────────────────────────────────────
@personas/tier-1b/api-architect.md
@.orchestrator/openapi.yaml

Finalise the OpenAPI spec. Add all error responses.
Run Spectral lint. Update .orchestrator/openapi.yaml


Tab 7 — DataModelAgent
─────────────────────────────────────────────
@personas/tier-1b/data-model-agent.md
@.orchestrator/openapi.yaml

Generate Prisma schema + migrations + seed data.
Write to prisma/


Tab 8 — BusinessLogicAgent
─────────────────────────────────────────────
@personas/tier-1b/business-logic-agent.md
@.orchestrator/openapi.yaml
@prisma/schema.prisma

Implement service layer + use cases.
Write to src/services/ and src/use-cases/
Target: >80% unit test coverage.


Tab 9 — AuthSecurityAgent
─────────────────────────────────────────────
@personas/tier-1b/auth-security-agent.md
@.orchestrator/openapi.yaml

Implement JWT auth, RBAC guards, rate limiting, CORS, security headers.
Write OWASP scan report to .orchestrator/reports/owasp_scan.md


Tab 10 — IntegrationAgent
─────────────────────────────────────────────
@personas/tier-1b/integration-agent.md

Implement all third-party integrations listed in task_plan.md.
Write to src/integrations/
```

---

### Step 4 — Cross-Cutting Squad (after FE + BE are done)

```
Tab 11 — QAOrchestrator
─────────────────────────────────────────────
@personas/tier-2/qa-orchestrator.md
@.orchestrator/openapi.yaml

Write full test suite: E2E (Playwright), API integration (Supertest),
contract (Pact), load (k6).
Write report to .orchestrator/reports/qa_signoff.md


Tab 12 — DevOpsAgent
─────────────────────────────────────────────
@personas/tier-2/devops-agent.md

Write Dockerfiles, docker-compose.yml, GitHub Actions CI/CD.
Write .env.example


Tab 13 — CodeReviewAgent
─────────────────────────────────────────────
@personas/tier-2/code-review-agent.md

Review all changed files. Run eslint, semgrep, complexity check.
Write report to .orchestrator/reports/code_review.md


Tab 14 — DocumentationAgent
─────────────────────────────────────────────
@personas/tier-2/documentation-agent.md
@.orchestrator/openapi.yaml

Generate API reference, README, ADRs, CHANGELOG.
Write to docs/


Tab 15 — PerformanceAgent
─────────────────────────────────────────────
@personas/tier-2/performance-agent.md

Run Lighthouse, bundle analysis, query EXPLAIN.
Apply optimisation patches.
Write report to .orchestrator/reports/performance.md
```

---

### Step 5 — Synthesis (final merge)

```
Tab 16 — SynthesisAgent
─────────────────────────────────────────────
@personas/tier-3/synthesis-agent.md
@.orchestrator/reports/qa_signoff.md
@.orchestrator/reports/code_review.md
@.orchestrator/reports/owasp_scan.md
@.orchestrator/reports/performance.md

All workstreams complete. Check quality gates.
Merge all feature branches: BE → FE → QA → infra → docs
Create the final PR with release notes.

BLOCK if: coverage < 80%, any E2E failed, blocking review issues > 0,
          OWASP critical > 0
```

---

## 4. Shared Context Folder (Replaces Redis)

Without a Redis server, agents communicate via plain files committed to the repo:

```
/project-root
└── .orchestrator/
    ├── task_plan.md          ← MasterOrchestrator writes this first
    ├── openapi.yaml          ← APIArchitect's source of truth (all agents read this)
    ├── component_map.json    ← UIArchitect writes this
    │
    ├── state/
    │   ├── fe_status.md      ← FE agents write their completion status
    │   ├── be_status.md      ← BE agents write their completion status
    │   └── qa_status.md      ← QA agent writes sign-off
    │
    └── reports/
        ├── a11y_audit.md     ← A11yUXAgent
        ├── code_review.md    ← CodeReviewAgent
        ├── owasp_scan.md     ← AuthSecurityAgent
        ├── performance.md    ← PerformanceAgent
        └── qa_signoff.md     ← QAOrchestrator
```

Every agent starts by reading `@.orchestrator/openapi.yaml` — that's the
shared contract tying all agents together.

---

## 5. The 7-Layer Stack — Claude Code Edition

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 7: YOU (Human-in-the-Loop)                               │
│  Review openapi.yaml → approve → review PR → merge              │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 6: ORCHESTRATION                                         │
│  You follow Steps 1–5 above                                     │
│  No LangGraph / SDK / API tokens needed                         │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 5: AGENT PERSONAS                                        │
│  personas/ MD files — loaded with @ in Claude Code             │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 4: TOOLS / SKILLS                                        │
│  Claude Code built-in: Read · Write · Edit · Bash · Glob · Grep│
├─────────────────────────────────────────────────────────────────┤
│  LAYER 3: MEMORY & CONTEXT                                      │
│  .orchestrator/ folder (replaces Redis)                         │
│  CLAUDE.md (session-scoped persona)                             │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 2: LLM INFERENCE                                         │
│  Claude Code — no separate API token needed                     │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 1: INFRASTRUCTURE                                        │
│  Git + your local machine                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. CLAUDE.md — Project Root Setup

Create this once. Claude Code reads it automatically in every session:

```markdown
# Project Orchestrator

This project uses the Full-Stack Agentic Orchestrator pattern.
All agents are defined in personas/ — reference them with @.

## Always read first
- @.orchestrator/task_plan.md
- @.orchestrator/openapi.yaml

## Persona files
- Orchestrator : @personas/tier-0/master-orchestrator.md
- UI Architect  : @personas/tier-1a/ui-architect.md
- Components    : @personas/tier-1a/component-developer.md
- Styling       : @personas/tier-1a/styling-agent.md
- State         : @personas/tier-1a/state-agent.md
- Accessibility : @personas/tier-1a/a11y-ux-agent.md
- API Design    : @personas/tier-1b/api-architect.md
- Data Model    : @personas/tier-1b/data-model-agent.md
- Business Logic: @personas/tier-1b/business-logic-agent.md
- Auth/Security : @personas/tier-1b/auth-security-agent.md
- Integration   : @personas/tier-1b/integration-agent.md
- QA            : @personas/tier-2/qa-orchestrator.md
- DevOps        : @personas/tier-2/devops-agent.md
- Code Review   : @personas/tier-2/code-review-agent.md
- Docs          : @personas/tier-2/documentation-agent.md
- Performance   : @personas/tier-2/performance-agent.md
- Synthesis     : @personas/tier-3/synthesis-agent.md

## Quality gates (block merge if any fail)
- Unit test coverage  > 80%
- E2E tests           all pass
- Blocking code issues 0
- OWASP critical      0
```

---

## 7. Git Worktree Setup (optional but recommended)

```bash
# One-time setup per feature
git worktree add .worktrees/fe-work    -b feature/fe-auth
git worktree add .worktrees/be-work    -b feature/be-auth
git worktree add .worktrees/qa-work    -b feature/qa-auth
git worktrees add .worktrees/infra-work -b feature/infra-auth

# Point each Claude Code tab at its worktree:
# Tab (ComponentDeveloper) → open .worktrees/fe-work/ as workspace
# Tab (BusinessLogicAgent) → open .worktrees/be-work/ as workspace

# After synthesis merge, clean up:
git worktree remove .worktrees/fe-work
git worktree remove .worktrees/be-work
git worktree remove .worktrees/qa-work
git worktree remove .worktrees/infra-work
```

---

← [Skills](skills.md) | [Frameworks →](frameworks.md) | [Quickstart →](quickstart.md)
