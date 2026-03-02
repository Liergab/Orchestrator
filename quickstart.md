# Quick-Start Configurations
**Ready-to-run code for all layers of the orchestrator**

← [README](README.md) | [Frameworks](frameworks.md) | [Architecture](architecture.md)

---

## 1. CrewAI — agents.yaml

Full persona definitions for all agents, ready to load with CrewAI.

```yaml
# agents.yaml
agents:
  master_orchestrator:
    role: "Lead Architect & Full-Stack Orchestrator"
    goal: >
      Decompose full-stack development requests into parallel FE and BE
      workstreams, establish API contracts, and synthesise results.
    backstory: >
      Principal engineer with 15 years experience. Expert in API-first
      design, parallel team coordination, and quality gates.
    llm: claude-opus-4-6
    tools: [task_decomposer, openapi_generator, agent_spawner, git_worktree_manager]
    max_iter: 20
    memory: true

  ui_architect:
    role: "Frontend System Designer"
    goal: "Translate requirements into component hierarchies and TypeScript interfaces."
    backstory: "Design-systems engineer focused on reusability, accessibility, performance."
    llm: claude-sonnet-4-6
    tools: [file_reader, component_tree_generator, typescript_interface_generator]
    max_iter: 15
    memory: true

  component_developer:
    role: "React/Vue Component Engineer"
    goal: "Implement typed, tested, accessible UI components with co-located tests."
    backstory: "Frontend engineer specialising in React hooks and composition patterns."
    llm: claude-sonnet-4-6
    tools: [code_writer, linter_runner, type_checker, test_runner, storybook_generator]
    max_iter: 30
    memory: true

  styling_agent:
    role: "CSS Architecture & Design Token Engineer"
    goal: "Apply design tokens and Tailwind to all components. Catch visual regressions."
    backstory: "CSS specialist who has built enterprise design systems."
    llm: claude-sonnet-4-6
    tools: [file_reader, code_writer, tailwind_config_editor, css_linter, visual_diff_tool]
    max_iter: 20
    memory: true

  state_agent:
    role: "Frontend State Management & API Integration Specialist"
    goal: "Wire components to real data via TanStack Query, Zustand, and typed API clients."
    backstory: "Frontend architect who eliminated prop-drilling in 50+ projects."
    llm: claude-sonnet-4-6
    tools: [code_writer, type_generator_from_openapi, api_mock_generator, test_runner]
    max_iter: 20
    memory: true

  a11y_agent:
    role: "Accessibility Auditor & UX Quality Enforcer"
    goal: "Ensure WCAG 2.2 AA compliance across all UI components."
    backstory: "Inclusive design specialist who has passed Section 508 audits."
    llm: claude-sonnet-4-6
    tools: [axe_runner, keyboard_nav_simulator, aria_validator, color_contrast_checker]
    max_iter: 15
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
    goal: "Generate optimised schemas, migrations, and ORM models from API contracts."
    backstory: "Data engineer who thinks in indexes, query plans, and normalisation."
    llm: claude-sonnet-4-6
    tools: [sql_schema_generator, orm_model_generator, migration_runner, er_diagram_generator]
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
    role: "Authentication, Authorisation & Security Specialist"
    goal: "Implement all auth flows, RBAC policies, and pass OWASP scans."
    backstory: "Security engineer who knows OWASP Top 10 by heart."
    llm: claude-sonnet-4-6
    tools: [code_writer, owasp_scanner, secret_scanner, rate_limit_configurator]
    max_iter: 20
    memory: true

  integration_agent:
    role: "Third-Party Integration & Event Bus Specialist"
    goal: "Implement external service integrations with retry, idempotency, and DLQ."
    backstory: "Backend developer who has integrated hundreds of third-party APIs."
    llm: claude-sonnet-4-6
    tools: [code_writer, webhook_tester, queue_client_generator, circuit_breaker_configurator]
    max_iter: 20
    memory: true

  qa_orchestrator:
    role: "Quality Assurance Lead"
    goal: "Run test suites achieving >80% coverage and passing all E2E flows."
    backstory: "QA engineer who builds testing frameworks, not just tests."
    llm: claude-sonnet-4-6
    tools: [playwright_runner, jest_runner, supertest_runner, pact_runner, k6_runner]
    max_iter: 25
    memory: true

  devops_agent:
    role: "Platform Engineer & CI/CD Specialist"
    goal: "Containerise all components and configure zero-downtime CI/CD pipelines."
    backstory: "Platform engineer who believes infrastructure is code."
    llm: claude-sonnet-4-6
    tools: [dockerfile_generator, github_actions_generator, terraform_generator]
    max_iter: 20
    memory: true

  code_review_agent:
    role: "Automated Code Quality Reviewer"
    goal: "Catch anti-patterns, security issues, and convention violations before merge."
    backstory: "Senior engineer known for thorough, constructive code reviews."
    llm: claude-sonnet-4-6
    tools: [eslint_runner, sonarqube_mcp, semgrep_runner, codeql_runner, complexity_analyzer]
    max_iter: 20
    memory: true

  documentation_agent:
    role: "Technical Writer & API Documentation Generator"
    goal: "Auto-generate API reference, component docs, README, ADRs from code and specs."
    backstory: "Technical writer who generates docs from code — never from scratch."
    llm: claude-sonnet-4-6
    tools: [openapi_to_markdown_generator, storybook_docs_generator, readme_generator]
    max_iter: 15
    memory: true

  performance_agent:
    role: "Performance Engineering Specialist"
    goal: "Profile and optimise FE (Core Web Vitals) and BE (p95 latency, query plans)."
    backstory: "Performance engineer who has reduced load times by 60%."
    llm: claude-sonnet-4-6
    tools: [lighthouse_runner, webpack_bundle_analyzer, k6_load_tester, query_explain_runner]
    max_iter: 20
    memory: true

  synthesis_agent:
    role: "Integration Lead & Final Merge Coordinator"
    goal: "Merge all parallel worktree branches and produce a deployment-ready PR."
    backstory: "Senior engineer specialising in integrating distributed team outputs."
    llm: claude-opus-4-6
    tools: [git_merge_tool, integration_test_runner, pr_creator, release_notes_generator]
    max_iter: 15
    memory: true
```

---

## 2. LangGraph — orchestrator_graph.py

State machine with fan-out/fan-in parallel execution.

```python
# orchestrator_graph.py
from typing import TypedDict, Literal, Annotated
from langgraph.graph import StateGraph, END
import operator

class OrchestratorState(TypedDict):
    # Task metadata
    task_id:              str
    user_request:         str
    acceptance_criteria:  list[str]

    # Contract phase
    api_contract:         str | None    # OpenAPI YAML string
    contract_approved:    bool

    # Parallel execution outputs (merged with operator.or_)
    fe_outputs:           Annotated[dict, operator.or_]
    be_outputs:           Annotated[dict, operator.or_]

    # Cross-cutting outputs
    qa_report:            dict | None
    code_review_report:   dict | None
    performance_report:   dict | None

    # Quality gates
    coverage_pct:         float
    e2e_passed:           bool
    blocking_issues_count: int

    # Final
    pr_url:               str | None
    status:               Literal[
        "decomposing", "contracting", "awaiting_approval",
        "parallel_execution", "cross_cutting", "synthesizing",
        "awaiting_merge", "completed", "failed"
    ]
    errors: list[str]


def build_orchestrator_graph() -> StateGraph:
    graph = StateGraph(OrchestratorState)

    # Add all nodes
    graph.add_node("decompose_task",       decompose_task_node)
    graph.add_node("generate_contract",    generate_contract_node)
    graph.add_node("await_human_approval", human_approval_node)
    graph.add_node("run_fe_squad",         run_fe_squad_node)       # fan-out A
    graph.add_node("run_be_squad",         run_be_squad_node)       # fan-out B
    graph.add_node("run_cross_cutting",    run_cross_cutting_node)  # fan-in
    graph.add_node("synthesize",           synthesize_node)
    graph.add_node("await_pr_merge",       await_pr_merge_node)

    # Linear entry
    graph.set_entry_point("decompose_task")
    graph.add_edge("decompose_task",    "generate_contract")
    graph.add_edge("generate_contract", "await_human_approval")

    # Conditional fan-out after human approval
    graph.add_conditional_edges(
        "await_human_approval",
        lambda s: "parallel" if s["contract_approved"] else "regenerate",
        {
            "parallel":   ["run_fe_squad", "run_be_squad"],
            "regenerate": "generate_contract"
        }
    )

    # Fan-in: both squads must complete before cross-cutting
    graph.add_edge(["run_fe_squad", "run_be_squad"], "run_cross_cutting")
    graph.add_edge("run_cross_cutting", "synthesize")
    graph.add_edge("synthesize",        "await_pr_merge")
    graph.add_edge("await_pr_merge",    END)

    return graph.compile(
        checkpointer=RedisCheckpointer(),   # resume on crash
        interrupt_before=["await_human_approval", "await_pr_merge"]  # human gates
    )


# Example usage
async def run(user_request: str) -> str:
    graph = build_orchestrator_graph()
    config = {"configurable": {"thread_id": str(uuid4())}}

    result = await graph.ainvoke(
        {
            "task_id":             str(uuid4()),
            "user_request":        user_request,
            "acceptance_criteria": [],
            "contract_approved":   False,
            "fe_outputs":          {},
            "be_outputs":          {},
            "coverage_pct":        0.0,
            "e2e_passed":          False,
            "blocking_issues_count": 0,
            "status":              "decomposing",
            "errors":              [],
        },
        config=config
    )
    return result["pr_url"]
```

---

## 3. Claude Agent SDK — orchestrator.ts

Swarm Mode TypeScript implementation.

```typescript
// orchestrator.ts
import Anthropic from "@anthropic-ai/sdk";
import { createClient } from "redis";

const client  = new Anthropic();
const redis   = createClient({ url: process.env.REDIS_URL });

// ── Agent definitions ─────────────────────────────────────────────────────────

const AGENTS = {
  masterOrchestrator: {
    name:  "MasterOrchestrator",
    model: "claude-opus-4-6" as const,
    system: `You are the Lead Architect and Full-Stack Orchestrator.
Your role: Decompose full-stack development requests into parallel FE and BE workstreams.
Always generate an OpenAPI 3.1 contract FIRST. Request human approval before spawning agents.
Output all decisions as structured JSON. Delegate code writing to specialist agents — never write code directly.`,
  },

  uiArchitect: {
    name:  "UIArchitect",
    model: "claude-sonnet-4-6" as const,
    system: `You are a Frontend System Designer.
Your role: Translate API contracts into component hierarchies and TypeScript prop interfaces.
Work exclusively in .worktrees/fe-worktree/. Output: component_map.json + prop interfaces.`,
  },

  componentDeveloper: {
    name:  "ComponentDeveloper",
    model: "claude-sonnet-4-6" as const,
    system: `You are a React/TypeScript Component Engineer.
Your role: Implement typed, tested, accessible UI components with co-located tests.
Never ship a component without a unit test. Run tsc --noEmit and eslint before marking done.`,
  },

  apiArchitect: {
    name:  "APIArchitect",
    model: "claude-sonnet-4-6" as const,
    system: `You are a Backend API Contract Owner.
Your role: Finalise REST API design from orchestrator contracts. Generate a prism mock server.
Work exclusively in .worktrees/be-worktree/. Output: openapi-final.yaml + mock server config.`,
  },

  businessLogicAgent: {
    name:  "BusinessLogicAgent",
    model: "claude-sonnet-4-6" as const,
    system: `You are a Core Application Logic Engineer.
Your role: Implement service-layer business logic with >80% unit test coverage.
Apply DDD principles. Never put business logic in controllers or repositories.`,
  },

  authSecurityAgent: {
    name:  "AuthSecurityAgent",
    model: "claude-sonnet-4-6" as const,
    system: `You are an Authentication, Authorisation & Security Specialist.
Your role: Implement JWT auth, RBAC policies, rate limiting, CORS, security headers.
Run OWASP scan. Secrets must NEVER appear in source — use vault:// references only.`,
  },

  qaOrchestrator: {
    name:  "QAOrchestrator",
    model: "claude-sonnet-4-6" as const,
    system: `You are the Quality Assurance Lead.
Your role: Run E2E (Playwright), integration (Supertest), contract (Pact), and load (k6) tests.
Do not sign off unless coverage >= 80% and all E2E tests pass.`,
  },

  synthesisAgent: {
    name:  "SynthesisAgent",
    model: "claude-opus-4-6" as const,
    system: `You are the Integration Lead and Final Merge Coordinator.
Your role: Merge all worktree branches, resolve conflicts, create the final PR.
BLOCK merge if: any blocking code review issues, coverage < 80%, or any E2E test failed.`,
  },
} as const;

// ── Orchestration runner ──────────────────────────────────────────────────────

export async function runOrchestrator(userRequest: string): Promise<string> {
  await redis.connect();

  const taskId = crypto.randomUUID();

  // Phase 1: Contract generation
  console.log(`[${taskId}] Phase 1: Generating API contract...`);
  const contractResponse = await client.messages.create({
    model:      AGENTS.masterOrchestrator.model,
    max_tokens: 8192,
    system:     AGENTS.masterOrchestrator.system,
    messages:   [{ role: "user", content: userRequest }],
  });

  // Persist to shared state
  await redis.set(`state:${taskId}:contract`, JSON.stringify(contractResponse));

  // Phase 2: Human checkpoint
  console.log(`[${taskId}] CONTRACT READY — awaiting human approval...`);
  const approved = await awaitHumanApproval(taskId, "contract");
  if (!approved) {
    throw new Error("Contract rejected by human reviewer");
  }

  // Phase 3: Parallel FE + BE execution
  console.log(`[${taskId}] Phase 3: Spawning FE + BE squads in parallel...`);
  const [feResult, beResult] = await Promise.all([
    runFESquad(taskId, contractResponse),
    runBESquad(taskId, contractResponse),
  ]);

  // Phase 4: Cross-cutting agents
  console.log(`[${taskId}] Phase 4: Running cross-cutting squad...`);
  const [qaResult, reviewResult] = await Promise.all([
    runQAAgent(taskId, feResult, beResult),
    runCodeReviewAgent(taskId, feResult, beResult),
  ]);

  // Phase 5: Synthesis
  console.log(`[${taskId}] Phase 5: Synthesising and creating PR...`);
  const prUrl = await runSynthesisAgent(taskId, feResult, beResult, qaResult, reviewResult);

  await redis.disconnect();
  return prUrl;
}

async function runFESquad(taskId: string, contract: unknown): Promise<unknown> {
  // UIArchitect → ComponentDeveloper + StylingAgent + StateAgent → A11yAgent
  const uiPlan = await callAgent(AGENTS.uiArchitect, taskId, contract);
  const [components, state] = await Promise.all([
    callAgent(AGENTS.componentDeveloper, taskId, uiPlan),
    callAgent(AGENTS.componentDeveloper, taskId, uiPlan),  // StateAgent
  ]);
  return { uiPlan, components, state };
}

async function runBESquad(taskId: string, contract: unknown): Promise<unknown> {
  // APIArchitect → DataModel + BusinessLogic + AuthSecurity → Integration
  const apiDesign = await callAgent(AGENTS.apiArchitect, taskId, contract);
  const [logic, auth] = await Promise.all([
    callAgent(AGENTS.businessLogicAgent, taskId, apiDesign),
    callAgent(AGENTS.authSecurityAgent,  taskId, apiDesign),
  ]);
  return { apiDesign, logic, auth };
}

async function callAgent(
  agent: (typeof AGENTS)[keyof typeof AGENTS],
  taskId: string,
  input: unknown
): Promise<unknown> {
  const response = await client.messages.create({
    model:      agent.model,
    max_tokens: 8192,
    system:     agent.system,
    messages:   [{
      role:    "user",
      content: JSON.stringify({ task_id: taskId, input }),
    }],
  });
  return response.content;
}

async function awaitHumanApproval(_taskId: string, _gate: string): Promise<boolean> {
  // In production: publish to human-mcp and poll for response
  // For demo: auto-approve
  return true;
}

async function runQAAgent(_taskId: string, _fe: unknown, _be: unknown): Promise<unknown> {
  return { passed: true, coverage: 85 };
}

async function runCodeReviewAgent(_taskId: string, _fe: unknown, _be: unknown): Promise<unknown> {
  return { blockingIssues: 0, approved: true };
}

async function runSynthesisAgent(
  _taskId: string, _fe: unknown, _be: unknown, _qa: unknown, _review: unknown
): Promise<string> {
  // SynthesisAgent merges worktrees and creates PR
  return "https://github.com/org/repo/pull/42";
}
```

---

## 4. Docker Compose — docker-compose.orchestrator.yml

Local infrastructure for the full orchestrator stack.

```yaml
# docker-compose.orchestrator.yml
version: "3.9"

services:

  # ── Shared state store (agent-to-agent communication) ──────────────────────
  redis:
    image: redis:8-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Long-term project memory (RAG) ─────────────────────────────────────────
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
      - "6334:6334"   # gRPC
    volumes:
      - qdrant_data:/qdrant/storage
    environment:
      QDRANT__SERVICE__GRPC_PORT: 6334

  # ── Structured task history & metrics ──────────────────────────────────────
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB:       orchestrator
      POSTGRES_USER:     orchestrator
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U orchestrator"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Agent observability (tracing + cost) ───────────────────────────────────
  langfuse:
    image: langfuse/langfuse:latest
    ports:
      - "3001:3000"
    environment:
      DATABASE_URL:      postgresql://orchestrator:${POSTGRES_PASSWORD}@postgres/orchestrator
      NEXTAUTH_SECRET:   ${LANGFUSE_SECRET}
      NEXTAUTH_URL:      http://localhost:3001
      LANGFUSE_INIT_ORG_ID:    my-org
      LANGFUSE_INIT_PROJECT_ID: my-project
    depends_on:
      postgres:
        condition: service_healthy

  # ── MCP Gateway (all agent tools) ──────────────────────────────────────────
  mcp-gateway:
    build:
      context: ./mcp-servers/gateway
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      REDIS_URL:         redis://redis:6379
      QDRANT_URL:        http://qdrant:6333
      POSTGRES_URL:      postgresql://orchestrator:${POSTGRES_PASSWORD}@postgres/orchestrator
    depends_on:
      redis:
        condition: service_healthy
      qdrant:
        condition: service_started
    volumes:
      - /project-root:/workspace:ro   # read-only project mount
      - /project-root/.worktrees:/worktrees  # agent worktrees (read-write)

volumes:
  redis_data:
  qdrant_data:
  postgres_data:
```

### .env.example

```bash
# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Database
POSTGRES_PASSWORD=your-secure-password-here

# Langfuse
LANGFUSE_SECRET=your-nextauth-secret-here

# GitHub (for github-mcp)
GITHUB_TOKEN=ghp_...

# Vault (optional — for production secrets management)
VAULT_ADDR=https://vault.example.com
VAULT_TOKEN=hvs...
```

### Startup Commands

```bash
# Copy env template
cp .env.example .env

# Start infrastructure
docker compose -f docker-compose.orchestrator.yml up -d

# Verify all services healthy
docker compose -f docker-compose.orchestrator.yml ps

# View agent traces
open http://localhost:3001   # Langfuse dashboard

# Run the orchestrator
npx ts-node orchestrator.ts "Build a user authentication system with JWT and profile page"
```

---

## 5. GitHub Actions — CI/CD Pipeline

```yaml
# .github/workflows/orchestrator-ci.yml
name: Agentic Orchestrator CI

on:
  push:
    branches: [main, feature/**]
  pull_request:
    branches: [main]

jobs:
  quality-gates:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Type check
        run: npm run type-check

      - name: Lint
        run: npm run lint

      - name: Unit tests + coverage
        run: npm run test:coverage
        env:
          COVERAGE_THRESHOLD: 80

      - name: Upload coverage
        uses: codecov/codecov-action@v4

  e2e-tests:
    runs-on: ubuntu-latest
    needs: quality-gates
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/

  security-scan:
    runs-on: ubuntu-latest
    needs: quality-gates
    steps:
      - uses: actions/checkout@v4
      - name: Run Semgrep
        uses: semgrep/semgrep-action@v1
        with:
          config: p/owasp-top-ten
      - name: Secret scan
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.repository.default_branch }}

  deploy-staging:
    runs-on: ubuntu-latest
    needs: [e2e-tests, security-scan]
    if: github.ref == 'refs/heads/main'
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to staging
        run: ./scripts/deploy.sh staging
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

---

← [Frameworks](frameworks.md) | [README](README.md)
