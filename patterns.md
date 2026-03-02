# Orchestration Patterns
**5 patterns for agentic full-stack development**

← [README](README.md) | [Personas](personas.md) | [Skills →](skills.md)

---

## Pattern Selector

| Pattern | Best For | Parallel | Human Gates | Speed |
|---|---|---|---|---|
| [A — Hierarchical Supervisor](#pattern-a--hierarchical-supervisor) | New features, greenfield | Yes | 3 | Medium |
| [B — Event-Driven](#pattern-b--event-driven) | CI/CD, drift, PR review | Yes | 1 | Fast |
| [C — Sequential Pipeline](#pattern-c--sequential-pipeline) | Compliance, audits | No | 3 | Slow |
| [D — Swarm / Parallel Specialists](#pattern-d--swarm--parallel-specialists) | Large refactors | Maximum | 2 | Fastest |
| [E — Supervisor-of-Supervisors](#pattern-e--supervisor-of-supervisors) | Enterprise monorepos | Yes | 4 | Medium |

---

## Pattern A — Hierarchical Supervisor

**The default pattern.** One orchestrator holds the plan and delegates downward.

```
┌─────────────────────────────────────────────────┐
│              SUPERVISOR ORCHESTRATOR             │
│                                                  │
│  1. Receive user request                         │
│  2. Analyse & decompose into subtasks            │
│  3. Establish contracts (API schema, data types) │
│  4. Assign tasks to specialist agents            │
│  5. Monitor progress via shared state            │
│  6. Validate outputs against acceptance criteria │
│  7. Synthesise final unified response            │
└──────────┬──────────────┬───────────────┬────────┘
           │              │               │
      [FE Squad]    [BE Squad]    [Cross-Cutting]
           │              │               │
      [Git WT-1]     [Git WT-2]    [Git WT-3]
                          │
                   [Synthesis Agent]
                          │
                   [Human Approval]
                          │
                   [Merge to main]
```

### When to use
- Complex multi-domain features requiring a shared API contract
- Greenfield development where FE and BE can be designed in parallel
- Any task where FE and BE have significant integration surface

### Human checkpoints (3)
1. **Contract approval** — Orchestrator presents OpenAPI spec before spawning agents
2. **Architecture review** — Cross-cutting squad presents design before implementation
3. **Final PR merge** — Synthesis Agent creates PR; human approves merge to main

### Advantages
- Clear accountability chain
- Conflicts caught at contract phase (cheap to fix)
- Easy to audit: every decision is logged to shared state

### Limitations
- Orchestrator is a single point of coordination (not failure — agents continue if orchestrator restarts from state)
- Slightly slower time-to-start than event-driven (contract phase adds T1–T2)

---

## Pattern B — Event-Driven

Agents subscribe to events on an **event bus** and react autonomously without a central coordinator per request.

```
┌──────────────────────────────────────────────────┐
│                  EVENT BUS                        │
│  Topics:                                          │
│    schema.changed    → FE Agent regenerates types │
│    test.failed       → QA Agent re-runs suite     │
│    pr.opened         → Review Agent triggers      │
│    build.broken      → DevOps Agent investigates  │
│    api.diff          → FE + BE Agents reconcile   │
└────┬──────────────┬──────────────┬───────────────┘
     │              │              │
 [FE Agent]    [BE Agent]    [QA Agent]
 schema.*       api.*         test.*
```

### Agent subscription map

| Agent | Subscribes to | Publishes |
|---|---|---|
| UIArchitect | `schema.changed` | `fe.architecture.ready` |
| StateAgent | `api.diff` | `fe.client.updated` |
| QAOrchestrator | `test.failed`, `pr.opened` | `qa.report` |
| CodeReviewAgent | `pr.opened` | `review.complete` |
| DevOpsAgent | `build.broken` | `infra.fixed` |

### When to use
- CI/CD pipeline agents that react to GitHub events
- Automated code review triggered on PR open
- Schema drift detection (when BE changes API without notifying FE)
- Continuous monitoring and self-healing systems

### Human checkpoints (1)
- Final PR merge (automated agents never merge to main unilaterally)

### Advantages
- Very fast response to changes (no polling)
- Highly decoupled — agents evolve independently
- Natural fit for existing CI/CD infrastructure

### Limitations
- Harder to reason about system state (no central task plan)
- Debugging requires good event log observability (use Langfuse)
- Risk of event storms if not rate-limited

---

## Pattern C — Sequential Pipeline

Strict ordering. Each stage must complete and pass its gate before the next starts.

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Requirements │───►│ Architecture │───►│   FE Agent   │
│    Agent     │    │    Agent     │    │              │
└──────────────┘    └──────────────┘    └──────┬───────┘
                                               │
┌──────────────┐    ┌──────────────┐    ┌──────▼───────┐
│  Deploy      │◄───│   Review     │◄───│   BE Agent   │
│    Agent     │    │    Agent     │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
```

### Stage gates

| Stage | Input Required | Output | Gate |
|---|---|---|---|
| Requirements | User request | Acceptance criteria | Human approval |
| Architecture | Acceptance criteria | API contract + ADRs | Human approval |
| FE Implementation | API contract | FE codebase | Type check + lint pass |
| BE Implementation | API contract | BE codebase | Unit tests >80% |
| Test Agent | FE + BE code | Test results | All tests pass |
| Review Agent | All outputs | Review report | 0 blocking issues |
| Deploy Agent | Approved code | Deployment | Human approval |

### When to use
- Compliance-heavy projects (SOC2, HIPAA, FedRAMP)
- Projects requiring full audit trails at each stage
- Regulated industries where every handoff must be documented

### Human checkpoints (3)
1. Requirements sign-off
2. Architecture / contract sign-off
3. Deployment approval

### Advantages
- Maximum traceability
- Clear stage boundaries make rollback straightforward
- Each gate prevents defects propagating forward

### Limitations
- Slowest overall time-to-delivery
- No parallelism — FE waits for BE and vice versa
- Not suitable for iterative / agile cadences

---

## Pattern D — Swarm / Parallel Specialists

Multiple agents of the **same type** work on different files or modules simultaneously, maximising throughput.

```
                    [Orchestrator]
                         │
         ┌───────────────┼───────────────┐
         │               │               │
[Component-Agent-1] [Component-Agent-2] [Component-Agent-3]
  /src/auth/*         /src/dashboard/*    /src/settings/*
  Git Worktree-A      Git Worktree-B      Git Worktree-C
         │               │               │
         └───────────────┼───────────────┘
                         │
                  [Synthesis Agent]
                    (fan-in merge)
```

### Swarm coordination rules

1. Orchestrator partitions the work into non-overlapping file domains
2. Each worker agent gets its own Git worktree — **no shared branches**
3. All workers report status to shared state store (Redis)
4. Synthesis Agent merges only when **all** workers complete successfully
5. If one worker fails, Orchestrator can reassign or rerun that partition only

### When to use
- Large refactors across many files (e.g., renaming, type migrations)
- Writing tests for an existing codebase in parallel
- Bulk code generation (e.g., generate CRUD endpoints for 20 entities)
- Feature flags needing changes across many modules

### Human checkpoints (2)
1. Orchestrator presents partition plan — human approves scope
2. Final PR merge

### Advantages
- Fastest overall throughput for large-scale tasks
- Easy to scale horizontally (add more worker agents)
- Failure isolation — one bad worker doesn't block others

### Limitations
- Requires careful work partitioning (no overlap)
- Synthesis merge can be complex if partitions touch shared files
- Higher token cost (more agents running concurrently)

---

## Pattern E — Supervisor-of-Supervisors

A global orchestrator coordinates multiple project-level supervisors, each running their own Pattern A or D setup.

```
┌──────────────────────────────────────┐
│      GLOBAL ORCHESTRATOR             │
│  (coordinates org-wide agents)       │
│  Manages: budgets, priorities,       │
│  cross-project dependencies          │
└──────┬───────────────┬───────────────┘
       │               │
┌──────▼──────┐  ┌─────▼───────┐
│  Project A  │  │  Project B  │
│ Supervisor  │  │ Supervisor  │
│ (Pattern A) │  │ (Pattern D) │
└──────┬──────┘  └──────┬──────┘
       │                │
  [FE][BE][QA]     [FE][BE][QA]
```

### When to use
- Platform teams managing 3+ product squads from one orchestrator
- Multi-project monorepos with shared libraries
- Enterprise environments where cross-project API contracts must be co-ordinated

### Human checkpoints (4)
1. Global task decomposition and project assignment
2. Per-project contract approval
3. Cross-project integration verification
4. Final deployment approval

### Advantages
- Full visibility across all projects from one control plane
- Cross-project dependency management (Project A API consumed by Project B)
- Centralised token budget and cost management

### Limitations
- Complex setup and observability requirements
- Global orchestrator itself can become a bottleneck
- Requires strong shared state infrastructure (Redis cluster)

---

## Execution Flow — Pattern A (Detailed)

```
T0  User submits request to MasterOrchestrator
T1  MasterOrchestrator.decompose() → task_plan.json
T2  MasterOrchestrator.generate_contract() → openapi.yaml
    [HUMAN CHECKPOINT 1: Contract Approval]
T3  MasterOrchestrator spawns FE Squad + BE Squad simultaneously
    │
    ├─ FE Track (T3–T6)
    │   UIArchitect → ComponentDeveloper → StateAgent
    │   StylingAgent → A11yUXAgent
    │
    └─ BE Track (T3–T6)
        APIArchitect → DataModelAgent → BusinessLogicAgent
        AuthSecurityAgent → IntegrationAgent
T6  Cross-Cutting Squad activates
    QAOrchestrator + CodeReviewAgent + PerformanceAgent + DevOpsAgent
T7  All gate checks pass
T7  SynthesisAgent merges all worktrees → creates PR
    [HUMAN CHECKPOINT 3: PR Review & Merge Approval]
T8  Merge to main → deployment pipeline triggered
```

---

← [README](README.md) | [Personas](personas.md) | [Skills →](skills.md) | [Architecture →](architecture.md)
