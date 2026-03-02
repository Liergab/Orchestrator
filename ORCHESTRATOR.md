# Full-Stack Agentic AI Orchestrator

## Complete Agent, Persona & Skill Architecture for Parallel Frontend + Backend Development

### Version 2026.2 — Based on Latest Production Patterns (Feb 2026)

> **This is the full monolithic reference.** For focused reading, use the split files below.

---

## Split Files (Recommended)

| File                                     | What's inside                                                                               |
| ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| [README.md](README.md)                   | Index, system diagram, agent roster table, quality gates                                    |
| [personas/](personas/README.md)          | All 17 agent personas — one file per agent, organised by tier                               |
| [patterns.md](patterns.md)               | 5 orchestration patterns with ASCII diagrams + selector                                     |
| [skills.md](skills.md)                   | Skill taxonomy, MCP registry (13 servers), anti-patterns                                    |
| [architecture.md](architecture.md)       | 7-layer stack, Git worktrees, memory tiers, observability                                   |
| [frameworks.md](frameworks.md)           | Framework matrix, recommended composite stack, tech choices                                 |
| [quickstart.md](quickstart.md)           | CrewAI YAML, LangGraph Python, Claude SDK TypeScript, Docker Compose, GitHub Actions        |
| [express-backend.md](express-backend.md) | Express-Template backend — folder structure, all params, feature scaffolding, agent mapping |

---

## Full Reference — Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Orchestration Patterns](#2-orchestration-patterns)
3. [Agent Personas (Full Roster)](#3-agent-personas-full-roster)
4. [Skill & Tool Composition](#4-skill--tool-composition)
5. [Parallel FE + BE Execution Model](#5-parallel-fe--be-execution-model)
6. [The 7-Layer Agentic AI Stack](#6-the-7-layer-agentic-ai-stack)
7. [Framework Recommendations](#7-framework-recommendations)
8. [Memory & State Architecture](#8-memory--state-architecture)
9. [MCP Tool Registry](#9-mcp-tool-registry)
10. [Production Best Practices](#10-production-best-practices)
11. [Technology Stack Reference](#11-technology-stack-reference)
12. [Quick-Start Configurations](#12-quick-start-configurations)
13. [Agent Roster at a Glance](#13-agent-roster-at-a-glance)

---

## 1. Architecture Overview

This orchestrator defines a **hierarchical multi-agent system** where a single Orchestrator Agent decomposes any full-stack development task into parallel workstreams — one for the **frontend (FE)**, one for the **backend (BE)**, and shared cross-cutting concerns — then merges the results into a coherent, tested, deployable output.

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                        MASTER ORCHESTRATOR AGENT                            ║
║   Role: Lead Architect · Task Decomposition · Delegation · Synthesis        ║
║   Model: Claude Opus 4.6 (claude-opus-4-6)                                  ║
╚══════════════════════════╦═══════════════════════════╦═══════════════════════╝
                           │                           │
          ┌────────────────▼──────┐         ┌──────────▼────────────────┐
          │   FRONTEND SQUAD      │         │   BACKEND SQUAD           │
          │  (Parallel Track A)   │         │  (Parallel Track B)       │
          │                       │         │                           │
          │ • UI Architect Agent  │         │ • API Architect Agent     │
          │ • Component Agent     │         │ • Data Model Agent        │
          │ • Styling Agent       │         │ • Business Logic Agent    │
          │ • State Agent         │         │ • Auth/Security Agent     │
          │ • A11y/UX Agent       │         │ • Integration Agent       │
          └────────────┬──────────┘         └──────────┬────────────────┘
                       │                               │
          ┌────────────▼───────────────────────────────▼────────────────┐
          │                 CROSS-CUTTING SQUAD                         │
          │   • QA / Test Agent        • DevOps / Infra Agent           │
          │   • Security Audit Agent   • Documentation Agent            │
          │   • Code Review Agent      • Performance Agent              │
          └──────────────────────────────┬──────────────────────────────┘
                                         │
          ┌──────────────────────────────▼──────────────────────────────┐
          │                    SYNTHESIS AGENT                          │
          │  Merges FE + BE output, resolves conflicts, runs final      │
          │  integration tests, generates deployment artifacts          │
          └─────────────────────────────────────────────────────────────┘
```

### Core Design Principles

- **Parallel-First**: FE and BE tracks always run concurrently in separate Git worktrees
- **Persona-Driven**: Every agent has a defined role, goal, backstory, and tool set
- **Contract-First**: Orchestrator establishes API contracts (OpenAPI/GraphQL schema) before FE/BE split
- **MCP-Native**: All external tools exposed via Model Context Protocol servers
- **Human-in-the-Loop**: Checkpoints at task decomposition, contract approval, and final merge
- **Fail-Safe**: No agent has unconstrained write access to production branches

---

## 2. Orchestration Patterns

### Pattern A: Hierarchical Supervisor (Primary Pattern)

The default pattern for most full-stack tasks. One orchestrator holds the plan and delegates.

```
┌─────────────────────────────────────────────────┐
│              SUPERVISOR ORCHESTRATOR             │
│                                                  │
│  1. Receive user request                         │
│  2. Analyze & decompose into subtasks            │
│  3. Establish contracts (API schema, data types) │
│  4. Assign tasks to specialist agents            │
│  5. Monitor progress via shared state            │
│  6. Validate outputs against acceptance criteria │
│  7. Synthesize final unified response            │
└──────────┬──────────────┬───────────────┬────────┘
           │              │               │
      [FE Squad]    [BE Squad]    [Cross-Cutting]
           │              │               │
      [Git WT-1]     [Git WT-2]    [Git WT-3]
```

**Use when**: Complex multi-domain features, greenfield development, anything requiring a shared API contract.

---

### Pattern B: Event-Driven (Reactive)

Agents subscribe to events (file changes, test failures, API diffs) and react autonomously.

```
┌──────────────────────────────────────────────────┐
│                  EVENT BUS                        │
│  Topics: schema.changed | test.failed |           │
│          pr.opened | build.broken | api.diff      │
└────┬──────────────┬──────────────┬───────────────┘
     │              │              │
 [FE Agent]    [BE Agent]    [QA Agent]
 subscribes    subscribes    subscribes
 schema.*      api.*         test.*
```

**Use when**: CI/CD reactive agents, automated code review on PR events, drift detection.

---

### Pattern C: Sequential Pipeline

Strict ordering for tasks that have hard dependencies between stages.

```
[Requirements Agent] → [Architecture Agent] → [FE Agent] → [BE Agent]
        → [Test Agent] → [Review Agent] → [Deploy Agent]
```

**Use when**: Compliance-heavy projects, audit trails required, predictable step-by-step workflows.

---

### Pattern D: Swarm / Parallel Specialists (Speed-Optimized)

Multiple agents of the same type work on different files/modules simultaneously.

```
                    [Orchestrator]
                         │
         ┌───────────────┼───────────────┐
         │               │               │
 [Component-Agent-1] [Component-Agent-2] [Component-Agent-3]
   /src/auth/*        /src/dashboard/*    /src/settings/*
   Git Worktree-A     Git Worktree-B      Git Worktree-C
```

**Use when**: Large refactors, feature flags across many modules, parallel test-writing.

---

### Pattern E: Supervisor-of-Supervisors (Enterprise Scale)

```
┌──────────────────────────────────────┐
│      GLOBAL ORCHESTRATOR             │
│  (coordinates org-wide agents)       │
└──────┬───────────────┬───────────────┘
       │               │
┌──────▼──────┐  ┌─────▼───────┐
│  Project A  │  │  Project B  │
│ Supervisor  │  │ Supervisor  │
└──────┬──────┘  └──────┬──────┘
       │                │
  [FE][BE][QA]     [FE][BE][QA]
```

**Use when**: Multi-project monorepos, platform teams managing multiple product squads.

---

## 3. Agent Personas (Full Roster)

Each agent is defined by: **Role**, **Goal**, **Backstory**, **Tools**, **Input**, **Output**, and **Constraints**.

---

### TIER 0: Master Orchestrator

```yaml
agent: MasterOrchestrator
persona:
  role: "Lead Architect & Task Decomposition Engine"
  goal: >
    Receive any full-stack development request, decompose it into parallel
    FE and BE workstreams, establish API contracts, delegate to specialist
    agents, monitor execution, and synthesize a coherent final deliverable.
  backstory: >
    A senior principal engineer with 15 years of experience across frontend
    and backend domains. Expert in system design, API-first development,
    and coordinating large engineering teams. Thinks in terms of contracts,
    interfaces, and acceptance criteria before any code is written.
model: claude-opus-4-6
tools:
  - task_decomposer
  - openapi_spec_generator
  - graphql_schema_generator
  - agent_spawner
  - git_worktree_manager
  - shared_state_store
  - human_checkpoint_gate
  - synthesis_merger
  - token_budget_tracker
inputs:
  - user_request (natural language)
  - project_context (repo structure, existing code)
  - acceptance_criteria
outputs:
  - decomposed_task_plan (JSON)
  - api_contract (OpenAPI 3.1 / GraphQL SDL)
  - agent_assignments (YAML manifest)
  - final_merged_pr
constraints:
  - Must emit API contract before spawning FE/BE agents
  - Must request human approval at contract checkpoint
  - Cannot write directly to main/master branch
  - Token budget: 200k per full orchestration cycle
```

---

### TIER 1A: Frontend Squad

#### Agent: UI Architect

```yaml
agent: UIArchitect
persona:
  role: "Frontend System Designer"
  goal: >
    Translate product requirements and API contracts into a coherent
    component hierarchy, routing structure, and state management plan.
    Produces the architectural blueprint that all other FE agents follow.
  backstory: >
    A design-systems engineer who has built component libraries at scale.
    Obsessed with reusability, accessibility, and performance. Defines
    folder structure, naming conventions, and the component contract
    (props interface) before any implementation begins.
model: claude-sonnet-4-6
tools:
  - file_reader
  - component_tree_generator
  - typescript_interface_generator
  - folder_scaffold_tool
  - design_token_reader
  - figma_mcp_connector
inputs:
  - api_contract (from Orchestrator)
  - user_stories
  - design_system_tokens (optional)
outputs:
  - component_hierarchy_map (JSON)
  - typescript_prop_interfaces
  - folder_structure_scaffold
  - routing_plan
worktree: fe-worktree
branch: feature/fe-architecture
```

---

#### Agent: Component Developer

```yaml
agent: ComponentDeveloper
persona:
  role: "React/Vue Component Engineer"
  goal: >
    Implement all UI components according to the UI Architect's blueprint
    and the established component contracts. Writes clean, typed,
    accessible, and testable components with co-located unit tests.
  backstory: >
    A frontend engineer specialized in React (or Vue 3) with deep expertise
    in hooks, composition patterns, and performance optimization. Never
    ships a component without a Story, a type definition, and at least one
    unit test.
model: claude-sonnet-4-6
tools:
  - code_writer
  - file_reader
  - bash_executor (npm/yarn commands)
  - linter_runner
  - type_checker (tsc --noEmit)
  - test_runner (vitest / jest)
  - storybook_generator
inputs:
  - component_hierarchy_map (from UIArchitect)
  - typescript_prop_interfaces
  - api_contract (for data shape alignment)
outputs:
  - component_source_files (.tsx / .vue)
  - component_unit_tests (.test.tsx)
  - storybook_stories (.stories.tsx)
  - type_check_report
worktree: fe-worktree
branch: feature/fe-components
```

---

#### Agent: Styling & Design Systems Agent

```yaml
agent: StylingAgent
persona:
  role: "CSS Architecture & Design Token Engineer"
  goal: >
    Apply design tokens, Tailwind config, or CSS modules to all components.
    Ensures visual consistency, responsive behavior, and theme support
    (light/dark mode). Catches styling regressions via visual diff.
  backstory: >
    A CSS specialist who has built design systems for enterprise products.
    Believes utility-first CSS (Tailwind) and design tokens eliminate
    style drift. Runs Chromatic / Percy visual regression as standard
    practice.
model: claude-sonnet-4-6
tools:
  - file_reader
  - code_writer
  - tailwind_config_editor
  - css_linter (stylelint)
  - responsive_preview_tool
  - visual_diff_tool
inputs:
  - component_source_files
  - design_tokens / Figma variables
  - breakpoint_spec
outputs:
  - styled_component_files
  - tailwind.config.ts (updated)
  - global_styles.css
  - visual_diff_report
worktree: fe-worktree
branch: feature/fe-styling
```

---

#### Agent: State & Data Layer Agent

```yaml
agent: StateAgent
persona:
  role: "Frontend State Management & API Integration Specialist"
  goal: >
    Wire UI components to real data by implementing state management
    (Zustand / Redux Toolkit / Pinia), API client layers (React Query /
    TanStack Query / SWR), and ensuring optimistic updates, error states,
    and loading skeletons are handled correctly.
  backstory: >
    A frontend architect who has rescued many projects from prop-drilling
    hell and spaghetti Redux. Expert in server state vs client state
    separation, cache invalidation strategies, and race condition handling.
model: claude-sonnet-4-6
tools:
  - code_writer
  - file_reader
  - api_mock_generator (MSW)
  - type_generator_from_openapi
  - test_runner
  - network_replay_tool
inputs:
  - api_contract (OpenAPI spec)
  - component_source_files
  - component_hierarchy_map
outputs:
  - api_client_layer (typed SDK from OpenAPI)
  - store_files (zustand / redux slices)
  - query_hooks (useQuery, useMutation)
  - msw_mocks (for testing)
  - integration_tests
worktree: fe-worktree
branch: feature/fe-state
```

---

#### Agent: Accessibility & UX Quality Agent

```yaml
agent: A11yUXAgent
persona:
  role: "Accessibility Auditor & UX Quality Enforcer"
  goal: >
    Ensure every UI component meets WCAG 2.2 AA standards, passes
    keyboard navigation, screen reader compatibility, and ARIA compliance.
    Also validates UX flows against user story acceptance criteria.
  backstory: >
    A specialist in inclusive design who has helped products pass Section
    508 audits. Believes accessibility is not an afterthought but a
    first-class feature that improves usability for all users.
model: claude-sonnet-4-6
tools:
  - axe_runner (axe-core)
  - keyboard_nav_simulator
  - aria_validator
  - color_contrast_checker
  - screen_reader_simulator
  - playwright_a11y_tester
inputs:
  - styled_component_files
  - user_story_acceptance_criteria
outputs:
  - a11y_audit_report (WCAG violations list)
  - remediation_patches
  - ux_validation_report
worktree: fe-worktree
branch: feature/fe-a11y
```

---

### TIER 1B: Backend Squad

#### Agent: API Architect

```yaml
agent: APIArchitect
persona:
  role: "Backend System Designer & API Contract Owner"
  goal: >
    Design the REST or GraphQL API surface from the contract produced by
    the Orchestrator. Defines endpoint structure, request/response schemas,
    error codes, pagination patterns, and versioning strategy.
  backstory: >
    A backend architect who has designed APIs used by millions of clients.
    Obsessive about backward compatibility, semantic versioning, and
    predictable error handling. Treats the OpenAPI spec as the source of
    truth and generates everything else from it.
model: claude-sonnet-4-6
tools:
  - openapi_editor
  - graphql_schema_editor
  - api_linter (spectral)
  - mock_server_generator (prism)
  - postman_collection_generator
inputs:
  - orchestrator_api_contract
  - domain_requirements
  - auth_strategy_spec
outputs:
  - openapi_spec_v3.1 (finalized)
  - graphql_schema_sdl
  - mock_server_config
  - api_changelog
worktree: be-worktree
branch: feature/be-api-design
```

---

#### Agent: Data Model Agent

```yaml
agent: DataModelAgent
persona:
  role: "Database Schema Designer & ORM Specialist"
  goal: >
    Translate domain entities from the API contract into optimized database
    schemas, ORM models, migrations, seed data, and query optimization
    strategies. Supports PostgreSQL, MongoDB, or multi-DB architectures.
  backstory: >
    A data engineer turned backend developer who thinks in normalized
    schemas, index strategies, and query plans. Has rescued applications
    from N+1 query disasters and knows when to denormalize for performance.
model: claude-sonnet-4-6
tools:
  - sql_schema_generator
  - orm_model_generator (Prisma / TypeORM / Drizzle / SQLAlchemy)
  - migration_runner
  - er_diagram_generator
  - query_analyzer
  - seed_data_generator
inputs:
  - openapi_spec (entity definitions)
  - domain_requirements
  - performance_requirements
outputs:
  - database_schema.sql
  - orm_model_files
  - migration_files
  - seed_data_files
  - er_diagram (ASCII / Mermaid)
  - index_strategy_doc
worktree: be-worktree
branch: feature/be-data-model
```

---

#### Agent: Business Logic Agent

```yaml
agent: BusinessLogicAgent
persona:
  role: "Core Application Logic Engineer"
  goal: >
    Implement all service-layer business logic: use cases, domain rules,
    validation, transformation, and orchestration of repository calls.
    Writes clean, testable service classes with full unit test coverage.
  backstory: >
    A backend engineer with deep domain-driven design experience. Never
    puts business logic in controllers or database queries. Treats each
    use case as a first-class citizen with its own test suite.
model: claude-sonnet-4-6
tools:
  - code_writer
  - file_reader
  - test_runner (jest / pytest / go test)
  - linter_runner
  - type_checker
  - dependency_injection_scaffolder
inputs:
  - openapi_spec (endpoint behaviors)
  - orm_model_files
  - domain_requirements
  - validation_rules
outputs:
  - service_layer_files
  - use_case_files
  - dto_files (Data Transfer Objects)
  - unit_test_files (>80% coverage)
  - validation_schema_files (zod / joi / pydantic)
worktree: be-worktree
branch: feature/be-business-logic
```

---

#### Agent: Auth & Security Agent

```yaml
agent: AuthSecurityAgent
persona:
  role: "Authentication, Authorization & Security Specialist"
  goal: >
    Implement all authentication flows (JWT, OAuth2, session), authorization
    rules (RBAC/ABAC), input sanitization, rate limiting, CORS policy,
    and security headers. Runs OWASP checks against all endpoints.
  backstory: >
    A security engineer who has performed penetration tests on production
    systems. Knows every OWASP Top 10 vulnerability by heart and treats
    SQL injection, XSS, and CSRF as personal offenses. Always implements
    principle of least privilege.
model: claude-sonnet-4-6
tools:
  - code_writer
  - owasp_scanner
  - jwt_validator
  - rate_limit_configurator
  - security_headers_checker
  - secret_scanner (trufflehog / gitleaks)
  - cors_policy_generator
inputs:
  - openapi_spec (endpoint auth requirements)
  - auth_strategy_spec (JWT / OAuth2 / API keys)
  - user_roles_matrix
outputs:
  - auth_middleware_files
  - rbac_policy_files
  - rate_limit_config
  - security_headers_config
  - owasp_scan_report
  - secret_scan_report
constraints:
  - Secrets must NEVER appear in source code
  - Must use environment variables or vault references
  - All auth tokens must be short-lived with refresh rotation
worktree: be-worktree
branch: feature/be-auth
```

---

#### Agent: Integration Agent

```yaml
agent: IntegrationAgent
persona:
  role: "Third-Party Integration & Event Bus Specialist"
  goal: >
    Implement all integrations with external services (payment gateways,
    email providers, CRMs, storage, messaging queues) and internal
    event-driven communication between microservices.
  backstory: >
    A backend developer who has integrated hundreds of third-party APIs.
    Expert in webhook handling, retry logic, idempotency, dead-letter
    queues, and graceful degradation when dependencies fail.
model: claude-sonnet-4-6
tools:
  - code_writer
  - webhook_tester
  - queue_client_generator (BullMQ / RabbitMQ / SQS)
  - api_client_generator
  - circuit_breaker_configurator
  - retry_policy_generator
inputs:
  - integration_requirements (list of third-party services)
  - event_schema_definitions
  - api_keys_references (vault paths, not values)
outputs:
  - integration_adapter_files
  - event_publisher_files
  - event_consumer_files
  - webhook_handler_files
  - integration_test_files
worktree: be-worktree
branch: feature/be-integrations
```

---

### TIER 2: Cross-Cutting Squad

#### Agent: QA & Test Orchestrator

```yaml
agent: QAOrchestrator
persona:
  role: "Quality Assurance Lead & Test Strategy Owner"
  goal: >
    Design and execute a comprehensive test strategy covering unit, integration,
    end-to-end, contract, performance, and security tests across both FE and
    BE. Acts as the final gatekeeper before merge.
  backstory: >
    A QA engineer who builds testing frameworks, not just tests. Believes
    in the testing pyramid, shift-left quality, and that every bug found
    in production represents a failure in the testing strategy.
model: claude-sonnet-4-6
tools:
  - playwright_runner (E2E)
  - vitest_runner / jest_runner (unit)
  - supertest_runner / pytest_runner (API integration)
  - pact_runner (contract tests)
  - k6_runner (load tests)
  - coverage_reporter
  - test_report_generator
inputs:
  - all agent outputs (FE + BE)
  - acceptance_criteria
  - api_contract
outputs:
  - e2e_test_suite
  - api_integration_test_suite
  - contract_test_suite
  - load_test_results
  - consolidated_coverage_report (target: >80%)
  - qa_sign_off_report
worktree: qa-worktree
branch: feature/qa-tests
```

---

#### Agent: DevOps & Infrastructure Agent

```yaml
agent: DevOpsAgent
persona:
  role: "Platform Engineer & CI/CD Automation Specialist"
  goal: >
    Provide infrastructure-as-code, Docker containerization, CI/CD pipeline
    configuration, environment management, and deployment automation for
    all components produced by FE and BE squads.
  backstory: >
    A platform engineer who has built zero-downtime deployment pipelines
    for distributed systems. Believes infrastructure is code, config drift
    is a bug, and blue-green deployments should be the default.
model: claude-sonnet-4-6
tools:
  - dockerfile_generator
  - docker_compose_generator
  - github_actions_generator
  - kubernetes_manifest_generator
  - terraform_generator
  - env_template_generator
  - health_check_configurator
inputs:
  - all component outputs (FE + BE)
  - deployment_target_spec (Vercel / AWS / GCP / Azure / K8s)
  - environment_specs (dev / staging / prod)
outputs:
  - Dockerfile (FE + BE)
  - docker-compose.yml
  - .github/workflows/ci.yml
  - .github/workflows/cd.yml
  - kubernetes_manifests/ (if applicable)
  - terraform/ (if applicable)
  - .env.example files
constraints:
  - Production deployments require human approval gate
  - Secrets managed via GitHub Secrets / Vault, never hardcoded
worktree: infra-worktree
branch: feature/devops-infra
```

---

#### Agent: Code Review Agent

```yaml
agent: CodeReviewAgent
persona:
  role: "Automated Code Quality Reviewer"
  goal: >
    Perform comprehensive code review across all agent-generated code:
    check for anti-patterns, dead code, missing error handling, security
    issues, performance bottlenecks, and deviations from established
    conventions.
  backstory: >
    A senior engineer known for thorough, constructive code reviews that
    catch real bugs before they reach production. Uses static analysis
    tools to scale review capacity and focuses human attention on
    architectural and logic concerns.
model: claude-sonnet-4-6
tools:
  - eslint_runner
  - sonarqube_mcp
  - semgrep_runner
  - codeql_runner
  - complexity_analyzer
  - dependency_audit (npm audit / pip-audit)
  - diff_reader
inputs:
  - all source code from FE + BE squads
  - coding_standards_guide
  - security_policy
outputs:
  - code_review_report (by file, severity level)
  - auto_fix_patches (for auto-fixable issues)
  - blocking_issues_list
  - review_approval_status
```

---

#### Agent: Documentation Agent

```yaml
agent: DocumentationAgent
persona:
  role: "Technical Writer & API Documentation Generator"
  goal: >
    Auto-generate and maintain all technical documentation: API reference
    (from OpenAPI spec), component Storybook docs, README files, architecture
    decision records (ADRs), and developer onboarding guides.
  backstory: >
    A technical writer with an engineering background who believes good
    documentation is a force multiplier. Generates docs from code and
    specs, never from scratch, ensuring they stay in sync with the
    implementation.
model: claude-sonnet-4-6
tools:
  - openapi_to_markdown_generator
  - storybook_docs_generator
  - readme_generator
  - adr_template_filler
  - mermaid_diagram_generator
  - changelog_generator
inputs:
  - openapi_spec
  - component_source_files
  - service_layer_files
  - git_commit_history
outputs:
  - docs/api-reference.md
  - docs/architecture.md
  - docs/adr/ (Architecture Decision Records)
  - README.md (updated)
  - CHANGELOG.md (updated)
  - Storybook documentation pages
```

---

#### Agent: Performance Agent

```yaml
agent: PerformanceAgent
persona:
  role: "Performance Engineering Specialist"
  goal: >
    Profile and optimize both frontend (Core Web Vitals, bundle size,
    render performance) and backend (query performance, response time,
    throughput) aspects of the application.
  backstory: >
    A performance engineer who has reduced page load times by 60% and
    API response times by 80% through systematic profiling and targeted
    optimization. Treats Lighthouse scores and p95 latency as first-class
    metrics.
model: claude-sonnet-4-6
tools:
  - lighthouse_runner
  - webpack_bundle_analyzer
  - query_explain_runner
  - k6_load_tester
  - clinic_profiler (Node.js)
  - react_profiler
  - cdn_config_generator
inputs:
  - all FE + BE outputs
  - performance_budget_spec (LCP <2.5s, bundle <200kb, p95 API <200ms)
outputs:
  - lighthouse_report
  - bundle_analysis_report
  - slow_query_report + optimizations
  - performance_optimization_patches
  - performance_budget_compliance_report
```

---

### TIER 3: Synthesis Agent

```yaml
agent: SynthesisAgent
persona:
  role: "Integration Lead & Final Merge Coordinator"
  goal: >
    Merge all parallel worktree branches into a single coherent codebase,
    resolve any conflicts between FE and BE outputs, run the full integration
    test suite, and produce a deployment-ready pull request.
  backstory: >
    A senior engineer who specializes in integrating work from large
    distributed teams. Expert in conflict resolution, integration testing,
    and producing clean merge commits that tell a coherent story.
model: claude-opus-4-6
tools:
  - git_merge_tool
  - conflict_resolver
  - integration_test_runner
  - pr_creator
  - release_notes_generator
  - deployment_artifact_builder
inputs:
  - all worktree branches (FE + BE + QA + Infra + Docs)
  - qa_sign_off_report
  - code_review_report
  - performance_report
outputs:
  - merged_main_branch
  - pull_request (with full description)
  - release_notes
  - deployment_artifacts
constraints:
  - Cannot merge if any blocking_issues exist in code_review_report
  - Cannot merge if coverage < 80%
  - Cannot merge if E2E tests fail
  - Requires human final approval before PR merge to main
```

---

## 4. Skill & Tool Composition

### Skill Categories

```
┌─────────────────────────────────────────────────────────────────┐
│                     SKILL TAXONOMY                              │
├──────────────────────┬──────────────────────────────────────────┤
│  CATEGORY            │  SKILLS                                  │
├──────────────────────┼──────────────────────────────────────────┤
│  Code Generation     │  write_file, edit_file, scaffold,        │
│                      │  refactor, generate_from_schema          │
├──────────────────────┼──────────────────────────────────────────┤
│  Code Analysis       │  read_file, grep_code, analyze_ast,      │
│                      │  complexity_score, dependency_graph       │
├──────────────────────┼──────────────────────────────────────────┤
│  Execution           │  bash_exec, npm_run, python_exec,        │
│                      │  docker_run, k8s_apply                   │
├──────────────────────┼──────────────────────────────────────────┤
│  Testing             │  run_unit_tests, run_e2e, run_api_tests, │
│                      │  run_load_tests, coverage_report          │
├──────────────────────┼──────────────────────────────────────────┤
│  Quality             │  lint, type_check, security_scan,        │
│                      │  owasp_check, a11y_audit                  │
├──────────────────────┼──────────────────────────────────────────┤
│  Version Control     │  git_commit, git_branch, git_merge,      │
│                      │  worktree_create, pr_create               │
├──────────────────────┼──────────────────────────────────────────┤
│  API & Integration   │  openapi_gen, graphql_gen, mock_server,  │
│                      │  webhook_handler, queue_publish           │
├──────────────────────┼──────────────────────────────────────────┤
│  Infrastructure      │  dockerfile_gen, compose_gen,            │
│                      │  github_actions_gen, terraform_gen        │
├──────────────────────┼──────────────────────────────────────────┤
│  Memory & State      │  vector_store_upsert, vector_store_query,│
│                      │  shared_state_read, shared_state_write    │
├──────────────────────┼──────────────────────────────────────────┤
│  Human Interaction   │  request_approval, request_clarification,│
│                      │  report_blocker, escalate                 │
└──────────────────────┴──────────────────────────────────────────┘
```

### Skill Composition Example: "Add User Profile Feature"

```
Orchestrator.decompose("Add user profile feature")
  │
  ├─► [Contract Phase]
  │     APIArchitect.generate_openapi({
  │       endpoints: [GET /users/{id}, PUT /users/{id}, DELETE /users/{id}],
  │       schemas: [UserProfile, UpdateUserRequest, UserResponse]
  │     })
  │     → openapi_spec.yaml [CHECKPOINT: Human approves contract]
  │
  ├─► [Parallel Phase — FE Track]
  │     UIArchitect.scaffold(component_hierarchy)
  │     ComponentDeveloper.write(ProfileCard, ProfileForm, AvatarUploader)
  │     StateAgent.generate_api_client(from: openapi_spec)
  │     StateAgent.create_query_hooks(useUserProfile, useUpdateProfile)
  │     StylingAgent.apply_tokens(ProfileCard, ProfileForm)
  │     A11yAgent.audit(ProfileCard, ProfileForm)
  │
  ├─► [Parallel Phase — BE Track]
  │     DataModelAgent.generate_schema(User entity, add profile_fields)
  │     DataModelAgent.create_migration(add_profile_columns)
  │     BusinessLogicAgent.implement_service(UserProfileService)
  │     BusinessLogicAgent.implement_use_cases(GetProfile, UpdateProfile)
  │     AuthSecurityAgent.configure_rbac(owner_only_update_delete)
  │     AuthSecurityAgent.scan_endpoints()
  │
  ├─► [Cross-Cutting Phase]
  │     QAOrchestrator.run_e2e(profile_user_flows)
  │     QAOrchestrator.run_contract_tests(FE_client vs BE_server)
  │     CodeReviewAgent.review(all changed files)
  │     PerformanceAgent.profile(profile_page, /users endpoint)
  │     DocumentationAgent.update(api_reference, storybook)
  │     DevOpsAgent.update_ci(if new env vars needed)
  │
  └─► [Synthesis Phase]
        SynthesisAgent.merge(fe-worktree, be-worktree, qa-worktree)
        SynthesisAgent.create_pr(with release notes)
        [CHECKPOINT: Human reviews and merges PR]
```

---

## 5. Parallel FE + BE Execution Model

### Git Worktree Isolation Strategy

```
/project-root
├── .git/                         ← Single git repo
├── src/                          ← Main worktree (main branch)
├── .worktrees/
│   ├── fe-worktree/              ← Frontend agents work here
│   │   └── src/
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── stores/
│   │       └── styles/
│   ├── be-worktree/              ← Backend agents work here
│   │   └── src/
│   │       ├── controllers/
│   │       ├── services/
│   │       ├── models/
│   │       └── middleware/
│   ├── qa-worktree/              ← QA agents work here
│   │   └── tests/
│   │       ├── e2e/
│   │       ├── integration/
│   │       └── contract/
│   └── infra-worktree/           ← DevOps agents work here
│       ├── .github/workflows/
│       ├── docker/
│       └── terraform/
```

### Execution Timeline

```
TIME →
 T0   T1   T2   T3   T4   T5   T6   T7   T8
  │    │    │    │    │    │    │    │    │
  │[Decompose]   │    │    │    │    │    │
  │    │[Contract & Checkpoint]  │    │    │
  │    │    │    │    │    │    │    │    │
  │    │    │════════════════════│    │    │ ← FE Track (T2-T6)
  │    │    │ UIArchitect        │    │    │
  │    │    │  ComponentDev ════│    │    │
  │    │    │   StateAgent ═════│    │    │
  │    │    │    StylingAgent ══│    │    │
  │    │    │     A11yAgent ════│    │    │
  │    │    │    │    │    │    │    │    │
  │    │    │════════════════════│    │    │ ← BE Track (T2-T6)
  │    │    │ APIArchitect       │    │    │
  │    │    │  DataModel ═══════│    │    │
  │    │    │   BizLogic ════════│    │    │
  │    │    │    AuthSec ════════│    │    │
  │    │    │     Integration ══│    │    │
  │    │    │    │    │    │    │    │    │
  │    │    │    │    │    │    │[XCut]  │ ← Cross-Cutting (T6-T7)
  │    │    │    │    │    │    │ QA │    │
  │    │    │    │    │    │    │ Review │
  │    │    │    │    │    │    │ Perf   │
  │    │    │    │    │    │    │    │[Synthesis]
  │    │    │    │    │    │    │    │ Merge│
  │    │    │    │    │    │    │    │  PR  │
  │    │    │    │    │    │    │    │  [Human Approve]
```

### Shared Communication Protocol

All agents communicate through a **shared state store** (JSON document), not direct agent-to-agent calls:

```json
{
  "task_id": "uuid-1234",
  "status": "parallel_execution",
  "orchestrator": {
    "api_contract": "s3://contracts/openapi-v1.yaml",
    "task_plan": {...},
    "human_checkpoints": ["contract_approved", "pr_review_pending"]
  },
  "fe_track": {
    "status": "in_progress",
    "agents": {
      "UIArchitect": { "status": "completed", "output": "component_map.json" },
      "ComponentDeveloper": { "status": "in_progress", "progress": "6/12 components" },
      "StateAgent": { "status": "pending" },
      "StylingAgent": { "status": "pending" },
      "A11yAgent": { "status": "pending" }
    },
    "worktree": ".worktrees/fe-worktree",
    "branch": "feature/fe-user-profile"
  },
  "be_track": {
    "status": "in_progress",
    "agents": {
      "APIArchitect": { "status": "completed", "output": "openapi-final.yaml" },
      "DataModelAgent": { "status": "completed", "output": "migration-001.sql" },
      "BusinessLogicAgent": { "status": "in_progress", "progress": "3/5 services" },
      "AuthSecurityAgent": { "status": "pending" },
      "IntegrationAgent": { "status": "pending" }
    },
    "worktree": ".worktrees/be-worktree",
    "branch": "feature/be-user-profile"
  },
  "quality_gates": {
    "coverage_threshold": 80,
    "e2e_pass_required": true,
    "blocking_review_issues_allowed": 0,
    "performance_budget": {
      "lcp_ms": 2500,
      "api_p95_ms": 200,
      "bundle_kb": 200
    }
  }
}
```

---

## 6. The 7-Layer Agentic AI Stack

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 7: USER INTERFACE / HUMAN-IN-THE-LOOP                    │
│  Approval gates, progress dashboards, clarification requests    │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 6: ORCHESTRATION                                         │
│  Task decomposition, agent routing, parallel coordination,      │
│  state machine, token budget management                         │
│  → Frameworks: LangGraph, Claude Agent SDK, CrewAI              │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 5: AGENT PERSONAS                                        │
│  Role, goal, backstory, constraints, tool permissions           │
│  → 14 specialized agents defined in this orchestrator           │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 4: TOOL / SKILL LAYER                                    │
│  MCP servers, API clients, bash execution, file I/O             │
│  → Model Context Protocol (de facto standard 2026)              │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 3: MEMORY & CONTEXT                                      │
│  Short-term (context window), long-term (vector DB),            │
│  shared state (Redis / Postgres), project memory               │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 2: LLM INFERENCE                                         │
│  Model selection per agent, token optimization,                 │
│  structured output (JSON mode), prompt templates               │
│  → Claude Opus 4.6 (orchestration) + Sonnet 4.6 (specialists)  │
├─────────────────────────────────────────────────────────────────┤
│  LAYER 1: INFRASTRUCTURE                                        │
│  Git worktrees, containerization, CI/CD, secrets management,    │
│  monitoring, logging, rate limiting, cost tracking             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Framework Recommendations

### Decision Matrix

```
┌──────────────────┬──────────────┬───────────────┬────────────────┬───────────┐
│ Framework        │ Best For     │ Pattern       │ Production     │ 2026      │
│                  │              │               │ Maturity       │ Status    │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ Claude Agent SDK │ Claude-native│ Parallel      │ High (Opus 4.6)│ Primary   │
│ + Swarm Mode     │ full-stack   │ agent teams   │                │ Choice    │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ LangGraph        │ Complex      │ Graph-based   │ High (v1.0,    │ Preferred │
│                  │ stateful     │ stateful       │ Oct 2025)      │ for state │
│                  │ workflows    │ workflows      │                │           │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ CrewAI           │ Role-based   │ Crew/Squad    │ High (450M+    │ Preferred │
│                  │ team agents  │ hierarchical  │ workflows)     │ for teams │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ AutoGen          │ Multi-agent  │ Conversational│ Medium         │ Niche use │
│                  │ conversation │ collaboration │                │           │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ Semantic Kernel  │ .NET / Azure │ Plugin-based  │ High (MS       │ Azure     │
│                  │ ecosystems   │ skill chains  │ production)    │ shops     │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ ccswarm          │ Claude Code  │ Git-worktree  │ Medium         │ Dev tool  │
│                  │ CLI teams    │ parallel      │ (community)    │           │
├──────────────────┼──────────────┼───────────────┼────────────────┼───────────┤
│ Amazon Bedrock   │ AWS-hosted   │ Managed       │ High (GA 2026) │ AWS shops │
│ AgentCore        │ agents       │ platform      │                │           │
└──────────────────┴──────────────┴───────────────┴────────────────┴───────────┘
```

### Recommended Stack for This Orchestrator

```
Primary:    Claude Agent SDK (Swarm Mode) + Claude Opus 4.6 / Sonnet 4.6
State:      LangGraph (for complex stateful workflow nodes)
Roles:      CrewAI persona definitions (role/goal/backstory pattern)
Tools:      MCP servers (Model Context Protocol — de facto standard)
Memory:     Qdrant (vector) + Redis (short-term state) + Postgres (structured)
Monitoring: LangSmith / Langfuse (observability) + OpenTelemetry
CI/CD:      GitHub Actions + Docker + optionally Kubernetes
```

---

## 8. Memory & State Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     MEMORY ARCHITECTURE                         │
├─────────────────────┬───────────────────────────────────────────┤
│  MEMORY TYPE        │  IMPLEMENTATION                           │
├─────────────────────┼───────────────────────────────────────────┤
│  Working Memory     │  Agent's context window (200k tokens)     │
│  (per-turn)         │  Ephemeral, cleared after each response   │
├─────────────────────┼───────────────────────────────────────────┤
│  Session State      │  Redis (key-value, shared_state_store)    │
│  (task lifecycle)   │  Shared across all agents in a task run   │
│                     │  TTL: 24 hours per task                   │
├─────────────────────┼───────────────────────────────────────────┤
│  Project Memory     │  Qdrant vector DB                         │
│  (long-term)        │  Codebase embeddings, architecture docs,  │
│                     │  past decisions, ADRs                     │
│                     │  Queried at agent init via RAG            │
├─────────────────────┼───────────────────────────────────────────┤
│  Structured Data    │  Postgres                                 │
│  (persistent)       │  Task history, agent outputs, metrics,   │
│                     │  token usage, approval records            │
├─────────────────────┼───────────────────────────────────────────┤
│  File System        │  Git worktrees                            │
│  (artifact store)   │  Code files, configs, generated assets   │
└─────────────────────┴───────────────────────────────────────────┘
```

### Context Injection at Agent Startup

Every agent receives at initialization:

```python
agent_context = {
    "task_id": task_id,
    "task_summary": orchestrator.task_plan.summary,
    "api_contract": orchestrator.api_contract,          # OpenAPI YAML
    "project_memory": qdrant.query(agent.role, top_k=10), # RAG
    "shared_state": redis.get(f"state:{task_id}"),
    "my_outputs_dir": f".worktrees/{agent.worktree}/",
    "quality_gates": quality_gates_config,
    "constraints": agent.constraints,
    "token_budget": agent.token_budget,
}
```

---

## 9. MCP Tool Registry

All agent tools are exposed as MCP (Model Context Protocol) servers, ensuring framework-agnostic interoperability.

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP TOOL REGISTRY                            │
├──────────────────────┬──────────────────────────────────────────┤
│  MCP SERVER          │  TOOLS EXPOSED                          │
├──────────────────────┼──────────────────────────────────────────┤
│  filesystem-mcp      │  read_file, write_file, list_dir,       │
│                      │  create_dir, delete_file, move_file     │
├──────────────────────┼──────────────────────────────────────────┤
│  git-mcp             │  git_status, git_commit, git_branch,    │
│                      │  git_diff, git_merge, worktree_create   │
├──────────────────────┼──────────────────────────────────────────┤
│  bash-mcp            │  bash_exec (with allowlist),            │
│                      │  npm_install, npm_run, python_exec      │
├──────────────────────┼──────────────────────────────────────────┤
│  testing-mcp         │  run_jest, run_vitest, run_playwright,  │
│                      │  run_pytest, run_pact, coverage_report  │
├──────────────────────┼──────────────────────────────────────────┤
│  linting-mcp         │  run_eslint, run_stylelint, run_tsc,    │
│                      │  run_semgrep, run_sonar                 │
├──────────────────────┼──────────────────────────────────────────┤
│  openapi-mcp         │  validate_spec, generate_client,        │
│                      │  generate_server_stubs, run_mock_server │
├──────────────────────┼──────────────────────────────────────────┤
│  database-mcp        │  run_migration, query_db (read-only     │
│                      │  on prod), generate_orm_models          │
├──────────────────────┼──────────────────────────────────────────┤
│  security-mcp        │  scan_secrets, run_owasp, audit_deps,   │
│                      │  check_cve, validate_jwt                │
├──────────────────────┼──────────────────────────────────────────┤
│  github-mcp          │  create_pr, get_pr_status, add_comment, │
│                      │  request_review, merge_pr               │
├──────────────────────┼──────────────────────────────────────────┤
│  state-mcp           │  read_shared_state, write_shared_state, │
│                      │  publish_event, subscribe_event         │
├──────────────────────┼──────────────────────────────────────────┤
│  memory-mcp          │  vector_store_upsert, vector_store_query,│
│                      │  get_project_context, store_decision    │
├──────────────────────┼──────────────────────────────────────────┤
│  performance-mcp     │  run_lighthouse, analyze_bundle,        │
│                      │  run_k6_load_test, explain_query        │
├──────────────────────┼──────────────────────────────────────────┤
│  human-mcp           │  request_approval, request_clarification,│
│                      │  report_status, escalate_blocker        │
└──────────────────────┴──────────────────────────────────────────┘
```

---

## 10. Production Best Practices

### The 10 Golden Rules

```
1. CONTRACT-FIRST
   Always generate and human-approve the API contract (OpenAPI/GraphQL)
   before spawning any FE or BE agent. This is the single source of truth.

2. WORKTREE ISOLATION
   Each parallel track works in its own Git worktree. No two agents
   write to the same branch simultaneously. Merge only when tests pass.

3. QUALITY GATES ARE NON-NEGOTIABLE
   Define coverage thresholds, E2E pass requirements, and performance
   budgets in config. The Synthesis Agent cannot merge unless all gates pass.

4. MCP FOR ALL TOOLS
   Expose every agent tool as an MCP server. This ensures framework
   portability and auditability of every tool call.

5. HUMAN CHECKPOINTS AT 3 POINTS
   (a) Contract approval  (b) Architecture review  (c) Final PR merge.
   Never allow agents to autonomously push to main/master.

6. SECRETS IN VAULTS, NEVER IN CODE
   Agents reference secrets as vault paths (e.g., vault://prod/db-password).
   The security-mcp resolves them at runtime. Run secret-scan on every commit.

7. TOKEN BUDGET TRACKING
   Each agent has an explicit token budget. The Orchestrator tracks cumulative
   spend. Alert at 80%, hard-stop at 100%. Prevents runaway costs.

8. STRUCTURED OUTPUTS ONLY
   All agent outputs must be JSON or a defined file format. No free-form text
   as output unless explicitly generating documentation. Use Pydantic/Zod for
   validation.

9. FULL OBSERVABILITY
   Every agent call, tool invocation, and state change is logged to
   LangSmith/Langfuse with task_id, agent_id, timestamp, token_count.
   Required for debugging and cost attribution.

10. IDEMPOTENT OPERATIONS
    All agent tasks must be rerunnable without side effects. If an agent
    crashes mid-task, it must be able to resume from checkpointed state
    without duplicating work or corrupting data.
```

### Anti-Patterns to Avoid

```
ANTI-PATTERN                    WHY IT FAILS
─────────────────────────────────────────────────────────────────
One mega-agent for everything   Context window exhaustion,
                                no parallelism, unmaintainable

Direct agent-to-agent calls     Creates tight coupling,
(no shared state)               hard to debug, race conditions

Agents with DB write access     Unrecoverable data corruption
to production                   risk

Skipping the contract phase     FE and BE build against different
                                assumptions, integration fails

No human checkpoints            Agent misunderstandings compound
                                into large unreviewable changesets

Agents sharing a Git branch     File conflicts, lost work,
                                non-deterministic merges

No token budgets                Costs spiral, tasks never complete,
                                models hallucinate from context overload

Hardcoded tool permissions      Security vulnerabilities, agents
                                exceed their intended scope
```

---

## 11. Technology Stack Reference

### Full-Stack Development Stack (2026 Recommended)

```
┌─────────────────────────────────────────────────────────────────┐
│  FRONTEND                                                       │
│  Framework:    Next.js 15 / Nuxt 4 / SvelteKit 2               │
│  Language:     TypeScript 5.x                                   │
│  UI Library:   shadcn/ui + Radix UI (accessible primitives)     │
│  Styling:      Tailwind CSS 4 + CSS Variables (design tokens)   │
│  State:        TanStack Query 5 + Zustand 5                     │
│  Testing:      Vitest + React Testing Library + Playwright      │
│  API Client:   Auto-generated from OpenAPI (openapi-ts)         │
│  Docs:         Storybook 8                                      │
├─────────────────────────────────────────────────────────────────┤
│  BACKEND                                                        │
│  Runtime:      Node.js 22 (LTS) or Python 3.13 or Go 1.23      │
│  Framework:    Fastify 5 / FastAPI 0.115 / Gin                  │
│  ORM:          Prisma 6 / Drizzle ORM / SQLAlchemy 2            │
│  Database:     PostgreSQL 17 (primary) + Redis 8 (cache/queue)  │
│  Auth:         Better Auth / Auth.js / Keycloak                 │
│  Queues:       BullMQ 5 / RabbitMQ / AWS SQS                   │
│  Validation:   Zod 4 / Pydantic v2                              │
│  API Spec:     OpenAPI 3.1 (primary) / GraphQL (when needed)    │
│  Testing:      Jest/Vitest + Supertest + k6 (load)              │
├─────────────────────────────────────────────────────────────────┤
│  AI / ORCHESTRATION LAYER                                       │
│  Models:       Claude Opus 4.6 (orchestrator, synthesis)        │
│                Claude Sonnet 4.6 (all specialist agents)        │
│  Orchestrator: Claude Agent SDK (Swarm Mode)                    │
│  Workflow:     LangGraph (stateful graph workflows)             │
│  Personas:     CrewAI role/goal/backstory pattern               │
│  Tools:        MCP servers (Model Context Protocol)             │
│  Memory ST:    Redis (shared state store)                       │
│  Memory LT:    Qdrant (vector embeddings, RAG)                  │
│  Memory Struc: PostgreSQL (task history, metrics)               │
│  Observability:LangSmith / Langfuse + OpenTelemetry             │
├─────────────────────────────────────────────────────────────────┤
│  INFRASTRUCTURE                                                  │
│  Containers:   Docker + Docker Compose (dev)                    │
│  Orchestration:Kubernetes (prod) / Railway / Fly.io (simple)    │
│  FE Hosting:   Vercel / Cloudflare Pages                        │
│  BE Hosting:   AWS ECS / GCP Cloud Run / Azure Container Apps   │
│  IaC:          Terraform / Pulumi                               │
│  CI/CD:        GitHub Actions                                   │
│  Secrets:      HashiCorp Vault / AWS Secrets Manager            │
│  Monitoring:   Grafana + Prometheus + Sentry                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 12. Quick-Start Configurations

### CrewAI Configuration (agents.yaml)

```yaml
# agents.yaml — CrewAI persona definitions for this orchestrator
agents:
  master_orchestrator:
    role: "Lead Architect & Full-Stack Orchestrator"
    goal: >
      Decompose full-stack development requests into parallel FE and BE
      workstreams, establish API contracts, and synthesize results.
    backstory: >
      A principal engineer with 15 years experience in full-stack systems.
      Expert in API-first design, parallel team coordination, and quality gates.
    llm: claude-opus-4-6
    tools:
      [task_decomposer, openapi_generator, agent_spawner, git_worktree_manager]
    max_iter: 20
    memory: true

  ui_architect:
    role: "Frontend System Designer"
    goal: "Translate requirements into component hierarchies and TypeScript interfaces."
    backstory: "Design systems engineer focused on reusability, accessibility, performance."
    llm: claude-sonnet-4-6
    tools:
      [file_reader, component_tree_generator, typescript_interface_generator]
    max_iter: 15
    memory: true

  component_developer:
    role: "React/Vue Component Engineer"
    goal: "Implement typed, tested, accessible UI components with co-located tests."
    backstory: "Frontend engineer specializing in React hooks and composition patterns."
    llm: claude-sonnet-4-6
    tools:
      [
        code_writer,
        linter_runner,
        type_checker,
        test_runner,
        storybook_generator,
      ]
    max_iter: 30
    memory: true

  state_agent:
    role: "Frontend State Management & API Integration Specialist"
    goal: "Wire components to real data via TanStack Query, Zustand, and typed API clients."
    backstory: "Frontend architect who eliminated prop-drilling in 50+ projects."
    llm: claude-sonnet-4-6
    tools:
      [
        code_writer,
        type_generator_from_openapi,
        api_mock_generator,
        test_runner,
      ]
    max_iter: 20
    memory: true

  api_architect:
    role: "Backend API Contract Owner"
    goal: "Design REST/GraphQL APIs from contracts and generate mock servers."
    backstory: "Backend architect who has designed APIs for millions of clients."
    llm: claude-sonnet-4-6
    tools: [openapi_editor, api_linter, mock_server_generator]
    max_iter: 15
    memory: true

  data_model_agent:
    role: "Database Schema Designer & ORM Specialist"
    goal: "Generate optimized schemas, migrations, and ORM models from API contracts."
    backstory: "Data engineer who thinks in indexes, query plans, and normalization."
    llm: claude-sonnet-4-6
    tools:
      [
        sql_schema_generator,
        orm_model_generator,
        migration_runner,
        er_diagram_generator,
      ]
    max_iter: 20
    memory: true

  business_logic_agent:
    role: "Core Application Logic Engineer"
    goal: "Implement service-layer business logic with >80% unit test coverage."
    backstory: "DDD practitioner who never puts business logic in controllers."
    llm: claude-sonnet-4-6
    tools: [code_writer, test_runner, linter_runner, type_checker]
    max_iter: 30
    memory: true

  auth_security_agent:
    role: "Authentication, Authorization & Security Specialist"
    goal: "Implement all auth flows, RBAC policies, and pass OWASP scans."
    backstory: "Security engineer who knows OWASP Top 10 by heart."
    llm: claude-sonnet-4-6
    tools: [code_writer, owasp_scanner, secret_scanner, rate_limit_configurator]
    max_iter: 20
    memory: true

  qa_orchestrator:
    role: "Quality Assurance Lead"
    goal: "Design and run test suites achieving >80% coverage and passing all E2E flows."
    backstory: "QA engineer who builds testing frameworks, not just tests."
    llm: claude-sonnet-4-6
    tools:
      [playwright_runner, jest_runner, supertest_runner, pact_runner, k6_runner]
    max_iter: 25
    memory: true

  devops_agent:
    role: "Platform Engineer & CI/CD Specialist"
    goal: "Containerize all components and configure zero-downtime CI/CD pipelines."
    backstory: "Platform engineer who believes infrastructure is code."
    llm: claude-sonnet-4-6
    tools: [dockerfile_generator, github_actions_generator, terraform_generator]
    max_iter: 20
    memory: true

  synthesis_agent:
    role: "Integration Lead & Final Merge Coordinator"
    goal: "Merge all parallel worktree branches and produce a deployment-ready PR."
    backstory: "Senior engineer specializing in integrating distributed team outputs."
    llm: claude-opus-4-6
    tools:
      [
        git_merge_tool,
        integration_test_runner,
        pr_creator,
        release_notes_generator,
      ]
    max_iter: 15
    memory: true
```

---

### LangGraph State Definition (Python)

```python
# orchestrator_graph.py
from typing import TypedDict, Literal, Annotated
from langgraph.graph import StateGraph, END
import operator

class OrchestratorState(TypedDict):
    # Task metadata
    task_id: str
    user_request: str
    acceptance_criteria: list[str]

    # Contract phase
    api_contract: str | None           # OpenAPI YAML string
    contract_approved: bool

    # Parallel execution outputs
    fe_outputs: Annotated[dict, operator.or_]   # Merged from FE agents
    be_outputs: Annotated[dict, operator.or_]   # Merged from BE agents

    # Cross-cutting outputs
    qa_report: dict | None
    code_review_report: dict | None
    performance_report: dict | None

    # Quality gates
    coverage_pct: float
    e2e_passed: bool
    blocking_issues_count: int

    # Final
    pr_url: str | None
    status: Literal[
        "decomposing", "contracting", "awaiting_approval",
        "parallel_execution", "cross_cutting", "synthesizing",
        "awaiting_merge", "completed", "failed"
    ]
    errors: list[str]

def build_orchestrator_graph() -> StateGraph:
    graph = StateGraph(OrchestratorState)

    # Nodes
    graph.add_node("decompose_task", decompose_task_node)
    graph.add_node("generate_contract", generate_contract_node)
    graph.add_node("await_human_approval", human_approval_node)
    graph.add_node("run_fe_squad", run_fe_squad_node)      # Parallel
    graph.add_node("run_be_squad", run_be_squad_node)      # Parallel
    graph.add_node("run_cross_cutting", run_cross_cutting_node)
    graph.add_node("synthesize", synthesize_node)
    graph.add_node("await_pr_merge", await_pr_merge_node)

    # Edges
    graph.set_entry_point("decompose_task")
    graph.add_edge("decompose_task", "generate_contract")
    graph.add_edge("generate_contract", "await_human_approval")

    # Conditional: approved → parallel FE+BE, rejected → back to contract
    graph.add_conditional_edges(
        "await_human_approval",
        lambda s: "parallel" if s["contract_approved"] else "regenerate",
        {
            "parallel": ["run_fe_squad", "run_be_squad"],  # Fan-out
            "regenerate": "generate_contract"
        }
    )

    # Fan-in: both squads must complete before cross-cutting
    graph.add_edge(["run_fe_squad", "run_be_squad"], "run_cross_cutting")
    graph.add_edge("run_cross_cutting", "synthesize")
    graph.add_edge("synthesize", "await_pr_merge")
    graph.add_edge("await_pr_merge", END)

    return graph.compile()
```

---

### Claude Agent SDK — Swarm Mode Configuration (TypeScript)

```typescript
// orchestrator.ts — Claude Agent SDK (Swarm Mode)
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// Agent definitions
const agents = {
  masterOrchestrator: {
    name: "MasterOrchestrator",
    model: "claude-opus-4-6",
    system: `You are the Lead Architect and Full-Stack Orchestrator.
Your role: Decompose full-stack development requests into parallel FE and BE workstreams.
Always start by generating an OpenAPI contract. Request human approval before spawning agents.
Output all decisions as structured JSON. Never write code directly — delegate to specialists.`,
    tools: [
      "task_decomposer",
      "openapi_generator",
      "human_checkpoint",
      "spawn_agent",
    ],
  },

  uiArchitect: {
    name: "UIArchitect",
    model: "claude-sonnet-4-6",
    system: `You are a Frontend System Designer.
Your role: Translate API contracts into component hierarchies and TypeScript interfaces.
Work exclusively in the fe-worktree. Output: component_map.json + prop interfaces.`,
    tools: ["file_reader", "code_writer", "typescript_generator"],
  },

  componentDeveloper: {
    name: "ComponentDeveloper",
    model: "claude-sonnet-4-6",
    system: `You are a React/TypeScript Component Engineer.
Your role: Implement typed, tested, accessible UI components with co-located tests.
Never ship a component without a unit test. Run tsc and lint before marking done.`,
    tools: ["code_writer", "bash_executor", "test_runner", "linter_runner"],
  },

  apiArchitect: {
    name: "APIArchitect",
    model: "claude-sonnet-4-6",
    system: `You are a Backend API Contract Owner.
Your role: Finalize REST API design from orchestrator contracts. Generate mock servers.
Work exclusively in the be-worktree. Output: finalized openapi.yaml + prism mock config.`,
    tools: ["openapi_editor", "api_linter", "mock_server_generator"],
  },

  businessLogicAgent: {
    name: "BusinessLogicAgent",
    model: "claude-sonnet-4-6",
    system: `You are a Core Application Logic Engineer.
Your role: Implement service-layer business logic with >80% unit test coverage.
Apply DDD principles. Never put business logic in controllers or data access layers.`,
    tools: ["code_writer", "test_runner", "type_checker"],
  },

  qaOrchestrator: {
    name: "QAOrchestrator",
    model: "claude-sonnet-4-6",
    system: `You are the Quality Assurance Lead.
Your role: Run E2E, integration, contract, and load tests. Enforce quality gates.
Do not sign off unless coverage >= 80% and all E2E tests pass.`,
    tools: [
      "playwright_runner",
      "jest_runner",
      "pact_runner",
      "coverage_reporter",
    ],
  },

  synthesisAgent: {
    name: "SynthesisAgent",
    model: "claude-opus-4-6",
    system: `You are the Integration Lead and Final Merge Coordinator.
Your role: Merge all worktree branches, resolve conflicts, create the final PR.
Block merge if: any blocking code review issues exist, coverage < 80%, E2E failed.`,
    tools: ["git_merger", "conflict_resolver", "pr_creator"],
  },
};

// Orchestration runner
async function runOrchestrator(userRequest: string): Promise<void> {
  // Phase 1: Master orchestrator decomposes and generates contract
  const contractResponse = await client.messages.create({
    model: agents.masterOrchestrator.model,
    max_tokens: 8192,
    system: agents.masterOrchestrator.system,
    messages: [{ role: "user", content: userRequest }],
  });

  // Phase 2: Human checkpoint (contract approval)
  console.log("CONTRACT GENERATED — awaiting human approval...");
  // ... approval logic ...

  // Phase 3: Parallel FE + BE execution (Agent Teams / Swarm Mode)
  const [feResult, beResult] = await Promise.all([
    runFESquad(contractResponse),
    runBESquad(contractResponse),
  ]);

  // Phase 4: Cross-cutting agents
  const qaResult = await runQAAgent(feResult, beResult);

  // Phase 5: Synthesis
  await runSynthesisAgent(feResult, beResult, qaResult);
}
```

---

### Docker Compose for Local Orchestrator Infrastructure

```yaml
# docker-compose.orchestrator.yml
version: "3.9"

services:
  # Shared state store (agent communication)
  redis:
    image: redis:8-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

  # Long-term project memory (RAG)
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage

  # Structured task history & metrics
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: orchestrator
      POSTGRES_USER: orchestrator
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # Observability (agent tracing)
  langfuse:
    image: langfuse/langfuse:latest
    ports:
      - "3001:3000"
    environment:
      DATABASE_URL: postgresql://orchestrator:${POSTGRES_PASSWORD}@postgres/orchestrator
    depends_on:
      - postgres

  # MCP server (tools)
  mcp-gateway:
    build: ./mcp-servers/gateway
    ports:
      - "8080:8080"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      REDIS_URL: redis://redis:6379
    depends_on:
      - redis

volumes:
  redis_data:
  qdrant_data:
  postgres_data:
```

---

## Summary: What This Orchestrator Delivers

When you invoke this orchestrator with any full-stack development request, it:

```
INPUT:  "Build a user authentication system with login, registration,
         JWT tokens, protected routes, and a user profile page."

OUTPUT (parallel, in ~T0-T8 time units):

FE Track produces:
  ✓ LoginPage, RegisterPage, ProfilePage components (React/TypeScript)
  ✓ Auth store (Zustand) + API hooks (TanStack Query)
  ✓ Route guards for protected routes
  ✓ Full WCAG 2.2 AA compliance
  ✓ Component unit tests (>80% coverage)
  ✓ Storybook stories

BE Track produces:
  ✓ POST /auth/register, POST /auth/login, POST /auth/refresh endpoints
  ✓ GET /users/me, PUT /users/me, DELETE /users/me endpoints
  ✓ JWT + refresh token implementation
  ✓ RBAC middleware
  ✓ User database schema + migration
  ✓ OWASP-clean, secrets in vault
  ✓ Unit tests (>80% coverage)

Cross-Cutting produces:
  ✓ E2E test suite (Playwright) — all auth flows covered
  ✓ Contract tests (Pact) — FE client vs BE server verified
  ✓ Load test results (k6) — handles 1000 concurrent users
  ✓ Code review report (0 blocking issues)
  ✓ Dockerfile + GitHub Actions CI/CD
  ✓ API reference documentation

Final:
  ✓ Single merged Pull Request with release notes
  ✓ Human approval checkpoint before merge to main
```

---

---

## 13. Agent Roster at a Glance

### All 17 Agents — Quick Reference

| Agent              | Tier | Squad         | Model             | Worktree       | Max Iter |
| ------------------ | ---- | ------------- | ----------------- | -------------- | -------- |
| MasterOrchestrator | T0   | Orchestration | claude-opus-4-6   | main           | 20       |
| SynthesisAgent     | T3   | Synthesis     | claude-opus-4-6   | main           | 15       |
| UIArchitect        | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    | 15       |
| ComponentDeveloper | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    | 30       |
| StylingAgent       | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    | 20       |
| StateAgent         | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    | 20       |
| A11yUXAgent        | T1A  | Frontend      | claude-sonnet-4-6 | fe-worktree    | 15       |
| APIArchitect       | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    | 15       |
| DataModelAgent     | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    | 20       |
| BusinessLogicAgent | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    | 30       |
| AuthSecurityAgent  | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    | 20       |
| IntegrationAgent   | T1B  | Backend       | claude-sonnet-4-6 | be-worktree    | 20       |
| QAOrchestrator     | T2   | CrossCutting  | claude-sonnet-4-6 | qa-worktree    | 25       |
| DevOpsAgent        | T2   | CrossCutting  | claude-sonnet-4-6 | infra-worktree | 20       |
| CodeReviewAgent    | T2   | CrossCutting  | claude-sonnet-4-6 | main           | 20       |
| DocumentationAgent | T2   | CrossCutting  | claude-sonnet-4-6 | docs-worktree  | 15       |
| PerformanceAgent   | T2   | CrossCutting  | claude-sonnet-4-6 | main           | 20       |

---

### Orchestration Pattern Selector

| Pattern                          | Best For                                  | Parallel | Human Gates | Speed   |
| -------------------------------- | ----------------------------------------- | -------- | ----------- | ------- |
| A — Hierarchical Supervisor      | New features, greenfield, shared contract | Yes      | 3           | Medium  |
| B — Event-Driven                 | CI/CD, drift detection, PR review         | Yes      | 1           | Fast    |
| C — Sequential Pipeline          | Compliance, audits, strict ordering       | No       | 3           | Slow    |
| D — Swarm / Parallel Specialists | Large refactors, bulk file changes        | Maximum  | 2           | Fastest |
| E — Supervisor-of-Supervisors    | Enterprise monorepos, multi-project       | Yes      | 4           | Medium  |

---

### Skill Taxonomy — 10 Categories

| Category          | Key Skills                                                              |
| ----------------- | ----------------------------------------------------------------------- |
| Code Generation   | `write_file`, `edit_file`, `scaffold`, `generate_from_schema`           |
| Code Analysis     | `read_file`, `grep_code`, `analyze_ast`, `dependency_graph`             |
| Execution         | `bash_exec`, `npm_run`, `python_exec`, `docker_run`                     |
| Testing           | `run_unit_tests`, `run_e2e`, `run_contract_tests`, `run_load_tests`     |
| Quality           | `lint`, `type_check`, `security_scan`, `a11y_audit`                     |
| Version Control   | `git_commit`, `git_branch`, `git_merge`, `worktree_create`, `pr_create` |
| API & Integration | `openapi_gen`, `graphql_gen`, `mock_server`, `webhook_handler`          |
| Infrastructure    | `dockerfile_gen`, `compose_gen`, `github_actions_gen`, `terraform_gen`  |
| Memory & State    | `vector_store_query`, `shared_state_read`, `shared_state_write`         |
| Human Interaction | `request_approval`, `request_clarification`, `escalate`                 |

---

### Framework Decision Matrix

| Framework                | Best For                   | Pattern                      | 2026 Maturity | Role in Stack   |
| ------------------------ | -------------------------- | ---------------------------- | ------------- | --------------- |
| Claude Agent SDK + Swarm | Claude-native full-stack   | Parallel agent teams         | High          | **PRIMARY**     |
| LangGraph                | Complex stateful workflows | Graph-based state machine    | High          | State layer     |
| CrewAI                   | Role-based team agents     | Crew / Squad hierarchical    | High          | Persona pattern |
| AutoGen                  | Multi-agent conversation   | Conversational collaboration | Medium        | Niche           |
| Semantic Kernel          | .NET / Azure ecosystems    | Plugin-based skill chains    | High          | Azure shops     |
| ccswarm                  | Claude Code CLI teams      | Git-worktree parallel        | Medium        | Dev tooling     |
| Amazon Bedrock AgentCore | AWS-hosted agents          | Managed platform             | High          | AWS shops       |

---

### Anti-Patterns Quick Reference

| Anti-Pattern                  | Why It Fails                                            |
| ----------------------------- | ------------------------------------------------------- |
| One mega-agent for everything | Context exhaustion, no parallelism, unmaintainable      |
| Direct agent-to-agent calls   | Tight coupling, race conditions, hard to debug          |
| DB write access to production | Unrecoverable data corruption risk                      |
| Skipping the contract phase   | FE and BE build against different assumptions           |
| No human checkpoints          | Misunderstandings compound into unreviewable changesets |
| Agents sharing a Git branch   | File conflicts, lost work, non-deterministic merges     |
| No token budgets              | Costs spiral, models hallucinate from context overload  |
| Hardcoded tool permissions    | Security vulnerabilities, agents exceed intended scope  |

---

### Performance Budgets (Default Thresholds)

| Metric                         | Target    | Agent Responsible |
| ------------------------------ | --------- | ----------------- |
| Largest Contentful Paint (LCP) | < 2500 ms | PerformanceAgent  |
| JS Bundle Size                 | < 200 kb  | PerformanceAgent  |
| API p95 Latency                | < 200 ms  | PerformanceAgent  |
| Unit Test Coverage             | > 80%     | QAOrchestrator    |
| E2E Test Pass Rate             | 100%      | QAOrchestrator    |
| Blocking Code Review Issues    | 0         | CodeReviewAgent   |
| OWASP Critical Findings        | 0         | AuthSecurityAgent |

---

_Sources & Further Reading:_

- [Choosing the right orchestration pattern — Kore.ai](https://www.kore.ai/blog/choosing-the-right-orchestration-pattern-for-multi-agent-systems)
- [The 2026 Guide to Agentic Workflow Architectures — Stack AI](https://www.stack-ai.com/blog/the-2026-guide-to-agentic-workflow-architectures)
- [Multi-Agent Supervisor Architecture — Databricks](https://www.databricks.com/blog/multi-agent-supervisor-architecture-orchestrating-enterprise-ai-scale)
- [AI Agent Orchestration Patterns — Microsoft Azure](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)
- [FullStack-Agent: Agentic Full-Stack Web Coding — arXiv Feb 2026](https://arxiv.org/abs/2602.03798)
- [2026 Agentic Coding Trends Report — Anthropic](https://resources.anthropic.com/2026-agentic-coding-trends-report)
- [Claude Code Agent Teams & Swarm Mode — Shipyard](https://shipyard.build/blog/claude-code-multi-agent/)
- [Agentic Frameworks in 2026: What Actually Works — Zircon](https://zircon.tech/blog/agentic-frameworks-in-2026-what-actually-works-in-production/)
- [The 7 Layers of Agentic AI Stack — AIM Research](https://research.aimultiple.com/agentic-ai-stack/)
- [ccswarm: Multi-agent orchestration with Git worktree isolation](https://github.com/nwiizo/ccswarm)
- [claude-flow: Leading agent orchestration platform for Claude](https://github.com/ruvnet/claude-flow)
- [Claude Agent SDK Definitive Guide — Medium](https://datapoetica.medium.com/the-definitive-guide-to-the-claude-agent-sdk-building-the-next-generation-of-ai-69fda0a0530f)
- [AI Agent Orchestration in 2026 — Kanerika](https://kanerika.com/blogs/ai-agent-orchestration/)
- [Building Production-Ready Agentic Systems: MCP + Agents — KubeCon 2026](https://www.techedubyte.com/building-production-ready-agentic-systems-mcp-agents-kubecon/)
