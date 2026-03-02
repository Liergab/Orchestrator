# Skills, Tools & MCP Registry
**Skill taxonomy · Tool composition · MCP servers · Anti-patterns**

← [README](README.md) | [Patterns](patterns.md) | [Architecture →](architecture.md)

---

## Skill Taxonomy — 10 Categories

| Category | Key Skills |
|---|---|
| **Code Generation** | `write_file`, `edit_file`, `scaffold`, `refactor`, `generate_from_schema` |
| **Code Analysis** | `read_file`, `grep_code`, `analyze_ast`, `complexity_score`, `dependency_graph` |
| **Execution** | `bash_exec`, `npm_run`, `python_exec`, `docker_run`, `k8s_apply` |
| **Testing** | `run_unit_tests`, `run_e2e`, `run_api_tests`, `run_load_tests`, `coverage_report` |
| **Quality** | `lint`, `type_check`, `security_scan`, `owasp_check`, `a11y_audit` |
| **Version Control** | `git_commit`, `git_branch`, `git_merge`, `worktree_create`, `pr_create` |
| **API & Integration** | `openapi_gen`, `graphql_gen`, `mock_server`, `webhook_handler`, `queue_publish` |
| **Infrastructure** | `dockerfile_gen`, `compose_gen`, `github_actions_gen`, `terraform_gen` |
| **Memory & State** | `vector_store_upsert`, `vector_store_query`, `shared_state_read`, `shared_state_write` |
| **Human Interaction** | `request_approval`, `request_clarification`, `report_blocker`, `escalate` |
| **Token Tracking** | `token_budget_check`, `token_budget_deduct`, `token_budget_alert`, `token_budget_report` |

---

## Agent ↔ Skill Mapping

| Agent | Primary Skills Used |
|---|---|
| MasterOrchestrator | `task_decomposer`, `openapi_gen`, `agent_spawner`, `human_checkpoint`, `shared_state_write` |
| UIArchitect | `read_file`, `scaffold`, `typescript_gen`, `component_tree_gen` |
| ComponentDeveloper | `write_file`, `run_unit_tests`, `lint`, `type_check`, `storybook_gen` |
| StylingAgent | `write_file`, `css_lint`, `visual_diff`, `tailwind_config_edit` |
| StateAgent | `write_file`, `openapi_client_gen`, `api_mock_gen`, `run_unit_tests` |
| A11yUXAgent | `axe_run`, `aria_validate`, `keyboard_nav_sim`, `color_contrast_check` |
| APIArchitect | `openapi_gen`, `api_lint`, `mock_server`, `graphql_gen` |
| DataModelAgent | `sql_schema_gen`, `orm_model_gen`, `migration_run`, `er_diagram_gen` |
| BusinessLogicAgent | `write_file`, `run_unit_tests`, `lint`, `type_check`, `di_scaffold` |
| AuthSecurityAgent | `owasp_scan`, `secret_scan`, `jwt_validate`, `cors_gen`, `rbac_gen` |
| IntegrationAgent | `webhook_handler`, `queue_client_gen`, `circuit_breaker_config`, `retry_policy_gen` |
| QAOrchestrator | `run_e2e`, `run_api_tests`, `run_load_tests`, `pact_run`, `coverage_report` |
| DevOpsAgent | `dockerfile_gen`, `compose_gen`, `github_actions_gen`, `terraform_gen` |
| CodeReviewAgent | `eslint_run`, `semgrep_run`, `codeql_run`, `complexity_analyze`, `dep_audit` |
| DocumentationAgent | `openapi_to_md`, `storybook_docs_gen`, `readme_gen`, `adr_fill`, `changelog_gen` |
| PerformanceAgent | `lighthouse_run`, `bundle_analyze`, `k6_run`, `query_explain`, `cdn_config_gen` |
| SynthesisAgent | `git_merge`, `conflict_resolve`, `integration_test_run`, `pr_create`, `release_notes_gen` |

---

## Skill Composition Example — "Add User Profile Feature"

```
Orchestrator.decompose("Add user profile feature")
  │
  ├─► [Contract Phase]
  │     APIArchitect.openapi_gen({
  │       endpoints: [GET /users/{id}, PUT /users/{id}, DELETE /users/{id}],
  │       schemas:   [UserProfile, UpdateUserRequest, UserResponse]
  │     })
  │     → openapi_spec.yaml
  │     [CHECKPOINT: Human approves contract]
  │
  ├─► [Parallel Phase — FE Track]
  │     UIArchitect.scaffold(component_hierarchy)
  │     ComponentDeveloper.write_file(ProfileCard, ProfileForm, AvatarUploader)
  │     StateAgent.openapi_client_gen(from: openapi_spec)
  │     StateAgent.write_file(useUserProfile, useUpdateProfile)
  │     StylingAgent.tailwind_config_edit(ProfileCard, ProfileForm)
  │     A11yAgent.axe_run(ProfileCard, ProfileForm)
  │
  ├─► [Parallel Phase — BE Track]
  │     DataModelAgent.sql_schema_gen(User entity, add profile_fields)
  │     DataModelAgent.migration_run(add_profile_columns)
  │     BusinessLogicAgent.write_file(UserProfileService)
  │     BusinessLogicAgent.write_file(GetProfile, UpdateProfile use-cases)
  │     AuthSecurityAgent.rbac_gen(owner_only_update_delete)
  │     AuthSecurityAgent.owasp_scan(profile endpoints)
  │
  ├─► [Cross-Cutting Phase]
  │     QAOrchestrator.run_e2e(profile_user_flows)
  │     QAOrchestrator.pact_run(FE_client vs BE_server)
  │     CodeReviewAgent.semgrep_run(all changed files)
  │     PerformanceAgent.lighthouse_run(profile_page)
  │     PerformanceAgent.query_explain(/users endpoint)
  │     DocumentationAgent.openapi_to_md(api_reference)
  │
  └─► [Synthesis Phase]
        SynthesisAgent.git_merge(fe-worktree, be-worktree, qa-worktree)
        SynthesisAgent.pr_create(with_release_notes)
        [CHECKPOINT: Human reviews and merges PR]
```

---

## MCP Tool Registry — 13 Servers

All agent tools are exposed as **Model Context Protocol (MCP)** servers,
ensuring framework-agnostic interoperability and full auditability of every
tool call.

| MCP Server | Tools Exposed |
|---|---|
| `filesystem-mcp` | `read_file`, `write_file`, `list_dir`, `create_dir`, `delete_file`, `move_file` |
| `git-mcp` | `git_status`, `git_commit`, `git_branch`, `git_diff`, `git_merge`, `worktree_create` |
| `bash-mcp` | `bash_exec` (allowlisted), `npm_install`, `npm_run`, `python_exec` |
| `testing-mcp` | `run_jest`, `run_vitest`, `run_playwright`, `run_pytest`, `run_pact`, `coverage_report` |
| `linting-mcp` | `run_eslint`, `run_stylelint`, `run_tsc`, `run_semgrep`, `run_sonar` |
| `openapi-mcp` | `validate_spec`, `generate_client`, `generate_server_stubs`, `run_mock_server` |
| `database-mcp` | `run_migration`, `query_db` (read-only on prod), `generate_orm_models` |
| `security-mcp` | `scan_secrets`, `run_owasp`, `audit_deps`, `check_cve`, `validate_jwt` |
| `github-mcp` | `create_pr`, `get_pr_status`, `add_comment`, `request_review`, `merge_pr` |
| `state-mcp` | `read_shared_state`, `write_shared_state`, `publish_event`, `subscribe_event` |
| `memory-mcp` | `vector_store_upsert`, `vector_store_query`, `get_project_context`, `store_decision` |
| `performance-mcp` | `run_lighthouse`, `analyze_bundle`, `run_k6_load_test`, `explain_query` |
| `human-mcp` | `request_approval`, `request_clarification`, `report_status`, `escalate_blocker` |

### MCP server config (claude_desktop_config.json)

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/project-root"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/project-root"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}" }
    },
    "bash": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-bash"],
      "env": { "ALLOWED_COMMANDS": "npm,npx,node,python,pytest,jest,vitest,playwright" }
    }
  }
}
```

---

## Token Budget Tracking

Token budgets are a **first-class skill** — not an afterthought. Every agent
has a budget, every skill invocation deducts from it, and the MasterOrchestrator
enforces hard stops. Without this, costs spiral and agents hallucinate from
context overload.

### Per-Agent Token Budgets

| Agent | Budget | Alert At (80%) | Hard Stop |
|---|---|---|---|
| MasterOrchestrator | 200,000 | 160,000 | 200,000 |
| SynthesisAgent | 150,000 | 120,000 | 150,000 |
| BusinessLogicAgent | 150,000 | 120,000 | 150,000 |
| ComponentDeveloper | 150,000 | 120,000 | 150,000 |
| QAOrchestrator | 120,000 | 96,000 | 120,000 |
| UIArchitect | 80,000 | 64,000 | 80,000 |
| StylingAgent | 80,000 | 64,000 | 80,000 |
| StateAgent | 80,000 | 64,000 | 80,000 |
| A11yUXAgent | 80,000 | 64,000 | 80,000 |
| APIArchitect | 80,000 | 64,000 | 80,000 |
| DataModelAgent | 80,000 | 64,000 | 80,000 |
| AuthSecurityAgent | 80,000 | 64,000 | 80,000 |
| IntegrationAgent | 80,000 | 64,000 | 80,000 |
| DevOpsAgent | 80,000 | 64,000 | 80,000 |
| CodeReviewAgent | 80,000 | 64,000 | 80,000 |
| DocumentationAgent | 80,000 | 64,000 | 80,000 |
| PerformanceAgent | 80,000 | 64,000 | 80,000 |
| **Full task (all agents)** | **~2,000,000** | — | — |

### Estimated Token Cost per Skill Category

| Skill Category | Avg Tokens / Call | Notes |
|---|---|---|
| Code Generation | 2,000 – 8,000 | Varies with file size |
| Code Analysis | 500 – 2,000 | Read-heavy, low generation |
| Execution | 100 – 500 | Command output only |
| Testing | 3,000 – 10,000 | Writing full test suites |
| Quality | 200 – 1,000 | Lint / type-check output parsing |
| Version Control | 100 – 300 | Git commands + diff summaries |
| API & Integration | 2,000 – 6,000 | Schema + client generation |
| Infrastructure | 1,000 – 4,000 | Dockerfile + workflow YAML |
| Memory & State | 300 – 1,000 | Vector query + state read/write |
| Human Interaction | 200 – 500 | Approval gate messages |
| Token Tracking | 50 – 100 | Ledger read/write (minimal) |

### The 4 Token Tracking Skills

```
token_budget_check(agent_id)
  → Returns: { used, remaining, budget, pct_used }
  → Called: at the start of every agent turn

token_budget_deduct(agent_id, tokens_used)
  → Deducts from agent's running total in Redis
  → Called: after every LLM API response

token_budget_alert(agent_id)
  → Fires when pct_used >= 80%
  → Action: agent summarises remaining work, switches to concise mode

token_budget_report(task_id)
  → Returns: per-agent breakdown + total for the task
  → Called: by MasterOrchestrator at end of each phase
```

### Token Ledger — Redis Schema

```json
{
  "task:uuid-1234:tokens": {
    "MasterOrchestrator":  { "budget": 200000, "used": 42100, "pct": 21.1 },
    "UIArchitect":         { "budget":  80000, "used": 18400, "pct": 23.0 },
    "ComponentDeveloper":  { "budget": 150000, "used": 67200, "pct": 44.8 },
    "StylingAgent":        { "budget":  80000, "used": 21300, "pct": 26.6 },
    "StateAgent":          { "budget":  80000, "used": 19800, "pct": 24.8 },
    "A11yUXAgent":         { "budget":  80000, "used": 12100, "pct": 15.1 },
    "APIArchitect":        { "budget":  80000, "used": 24600, "pct": 30.8 },
    "DataModelAgent":      { "budget":  80000, "used": 31200, "pct": 39.0 },
    "BusinessLogicAgent":  { "budget": 150000, "used": 88900, "pct": 59.3 },
    "AuthSecurityAgent":   { "budget":  80000, "used": 29400, "pct": 36.8 },
    "IntegrationAgent":    { "budget":  80000, "used": 22700, "pct": 28.4 },
    "QAOrchestrator":      { "budget": 120000, "used": 54300, "pct": 45.3 },
    "DevOpsAgent":         { "budget":  80000, "used": 18900, "pct": 23.6 },
    "CodeReviewAgent":     { "budget":  80000, "used": 27600, "pct": 34.5 },
    "DocumentationAgent":  { "budget":  80000, "used": 21100, "pct": 26.4 },
    "PerformanceAgent":    { "budget":  80000, "used": 19800, "pct": 24.8 },
    "SynthesisAgent":      { "budget": 150000, "used": 0,     "pct":  0.0 },
    "_task_total": {
      "budget": 2000000,
      "used":   519400,
      "pct":    26.0,
      "estimated_cost_usd": 2.08
    }
  }
}
```

### Token Budget Enforcement Flow

```
Agent turn starts
       │
       ▼
token_budget_check(agent_id)
       │
       ├── pct_used < 80%  → continue normally
       │
       ├── pct_used >= 80% → token_budget_alert()
       │                      agent switches to concise mode:
       │                      - shorter responses
       │                      - no exploratory tool calls
       │                      - summarise remaining work
       │
       └── pct_used >= 100% → HARD STOP
                               agent reports partial work to shared_state
                               MasterOrchestrator notified
                               human_checkpoint_gate("budget_exceeded")
```

### Token Budget — Python Implementation

```python
# token_tracker.py
import redis
from dataclasses import dataclass

PRICE_PER_1K = {
    "claude-opus-4-6":   {"input": 0.015, "output": 0.075},
    "claude-sonnet-4-6": {"input": 0.003, "output": 0.015},
}

@dataclass
class TokenUsage:
    used:      int
    budget:    int
    remaining: int
    pct_used:  float
    alert:     bool   # True when >= 80%
    hard_stop: bool   # True when >= 100%

class TokenTracker:
    def __init__(self, redis_client: redis.Redis, task_id: str):
        self.redis    = redis_client
        self.task_id  = task_id
        self.key      = f"task:{task_id}:tokens"

    def check(self, agent_id: str) -> TokenUsage:
        data = self.redis.hget(self.key, agent_id)
        rec  = json.loads(data) if data else {"used": 0, "budget": BUDGETS[agent_id]}
        pct  = (rec["used"] / rec["budget"]) * 100
        return TokenUsage(
            used      = rec["used"],
            budget    = rec["budget"],
            remaining = rec["budget"] - rec["used"],
            pct_used  = round(pct, 1),
            alert     = pct >= 80,
            hard_stop = pct >= 100,
        )

    def deduct(self, agent_id: str, tokens: int) -> TokenUsage:
        pipe = self.redis.pipeline()
        pipe.hincrby(self.key, f"{agent_id}:used", tokens)
        pipe.execute()
        return self.check(agent_id)

    def report(self) -> dict:
        all_data = self.redis.hgetall(self.key)
        total_used   = sum(v["used"]   for v in all_data.values())
        total_budget = sum(v["budget"] for v in all_data.values())
        return {
            "agents":             all_data,
            "task_total_used":    total_used,
            "task_total_budget":  total_budget,
            "task_pct_used":      round((total_used / total_budget) * 100, 1),
            "estimated_cost_usd": self._estimate_cost(all_data),
        }

    def _estimate_cost(self, data: dict) -> float:
        total = 0.0
        for agent_id, rec in data.items():
            model  = AGENT_MODELS[agent_id]
            price  = PRICE_PER_1K[model]
            # assume 60% input / 40% output split
            total += (rec["used"] * 0.6 / 1000) * price["input"]
            total += (rec["used"] * 0.4 / 1000) * price["output"]
        return round(total, 4)

BUDGETS = {
    "MasterOrchestrator": 200_000,
    "SynthesisAgent":     150_000,
    "BusinessLogicAgent": 150_000,
    "ComponentDeveloper": 150_000,
    "QAOrchestrator":     120_000,
    # all others:
    **{k: 80_000 for k in [
        "UIArchitect","StylingAgent","StateAgent","A11yUXAgent",
        "APIArchitect","DataModelAgent","AuthSecurityAgent","IntegrationAgent",
        "DevOpsAgent","CodeReviewAgent","DocumentationAgent","PerformanceAgent",
    ]}
}

AGENT_MODELS = {
    "MasterOrchestrator": "claude-opus-4-6",
    "SynthesisAgent":     "claude-opus-4-6",
    **{k: "claude-sonnet-4-6" for k in BUDGETS if k not in
       ("MasterOrchestrator","SynthesisAgent")}
}
```

### Token Budget — TypeScript Implementation

```typescript
// token-tracker.ts
import { createClient } from "redis";

const BUDGETS: Record<string, number> = {
  MasterOrchestrator:  200_000,
  SynthesisAgent:      150_000,
  BusinessLogicAgent:  150_000,
  ComponentDeveloper:  150_000,
  QAOrchestrator:      120_000,
  // all T1A / T1B / T2 specialists:
  UIArchitect: 80_000, StylingAgent: 80_000, StateAgent: 80_000,
  A11yUXAgent: 80_000, APIArchitect: 80_000, DataModelAgent: 80_000,
  AuthSecurityAgent: 80_000, IntegrationAgent: 80_000,
  DevOpsAgent: 80_000, CodeReviewAgent: 80_000,
  DocumentationAgent: 80_000, PerformanceAgent: 80_000,
};

const PRICE_PER_1K = {
  "claude-opus-4-6":   { input: 0.015, output: 0.075 },
  "claude-sonnet-4-6": { input: 0.003, output: 0.015 },
} as const;

export class TokenTracker {
  constructor(
    private redis: ReturnType<typeof createClient>,
    private taskId: string
  ) {}

  private key = `task:${this.taskId}:tokens`;

  async check(agentId: string) {
    const raw  = await this.redis.hGet(this.key, agentId);
    const rec  = raw ? JSON.parse(raw) : { used: 0, budget: BUDGETS[agentId] };
    const pct  = (rec.used / rec.budget) * 100;
    return {
      used:      rec.used,
      budget:    rec.budget,
      remaining: rec.budget - rec.used,
      pctUsed:   Math.round(pct * 10) / 10,
      alert:     pct >= 80,    // switch to concise mode
      hardStop:  pct >= 100,   // halt agent
    };
  }

  async deduct(agentId: string, tokens: number) {
    const current = await this.check(agentId);
    const updated = { used: current.used + tokens, budget: current.budget };
    await this.redis.hSet(this.key, agentId, JSON.stringify(updated));
    return this.check(agentId);
  }

  async report() {
    const all  = await this.redis.hGetAll(this.key);
    const rows = Object.entries(all).map(([id, raw]) => ({
      agent: id, ...JSON.parse(raw),
    }));
    const totalUsed   = rows.reduce((s, r) => s + r.used, 0);
    const totalBudget = rows.reduce((s, r) => s + r.budget, 0);
    return {
      agents:           rows,
      totalUsed,
      totalBudget,
      pctUsed:          Math.round((totalUsed / totalBudget) * 1000) / 10,
      estimatedCostUsd: this.estimateCost(rows),
    };
  }

  private estimateCost(rows: Array<{ agent: string; used: number }>) {
    const opusAgents = new Set(["MasterOrchestrator", "SynthesisAgent"]);
    return rows.reduce((sum, { agent, used }) => {
      const model  = opusAgents.has(agent) ? "claude-opus-4-6" : "claude-sonnet-4-6";
      const price  = PRICE_PER_1K[model];
      return sum + (used * 0.6 / 1000) * price.input
                 + (used * 0.4 / 1000) * price.output;
    }, 0);
  }
}

// Usage inside every agent turn:
export async function withTokenTracking<T>(
  tracker:  TokenTracker,
  agentId:  string,
  fn:       () => Promise<{ result: T; tokensUsed: number }>
): Promise<T> {
  const before = await tracker.check(agentId);
  if (before.hardStop) throw new Error(`[${agentId}] Token budget exhausted`);
  if (before.alert)    console.warn(`[${agentId}] Token budget at ${before.pctUsed}% — switching to concise mode`);

  const { result, tokensUsed } = await fn();
  await tracker.deduct(agentId, tokensUsed);
  return result;
}
```

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails |
|---|---|
| One mega-agent for everything | Context exhaustion, no parallelism, unmaintainable prompt |
| Direct agent-to-agent calls | Tight coupling, race conditions, hard to debug |
| Agents with DB write access to production | Unrecoverable data corruption risk |
| Skipping the contract phase | FE and BE build against different assumptions — integration fails |
| No human checkpoints | Agent misunderstandings compound into large unreviewable changesets |
| Agents sharing a Git branch | File conflicts, lost work, non-deterministic merges |
| No token budgets | Costs spiral, tasks never complete, models hallucinate from overload |
| Hardcoded tool permissions | Security vulnerabilities, agents exceed their intended scope |
| Free-form text as agent output | Downstream agents cannot parse it — always use JSON + schema validation |
| No observability | Impossible to debug failures, no cost attribution, no audit trail |

---

## Quality Gates — Default Thresholds

| Gate | Threshold | Blocks | Responsible Agent |
|---|---|---|---|
| Unit test coverage | > 80% | Synthesis merge | QAOrchestrator |
| E2E test pass rate | 100% | Synthesis merge | QAOrchestrator |
| Blocking code review issues | 0 | Synthesis merge | CodeReviewAgent |
| OWASP critical findings | 0 | Synthesis merge | AuthSecurityAgent |
| Secret scan findings | 0 | Any commit | AuthSecurityAgent |
| LCP (web performance) | < 2500 ms | Performance sign-off | PerformanceAgent |
| API p95 latency | < 200 ms | Performance sign-off | PerformanceAgent |
| JS bundle size | < 200 kb | Performance sign-off | PerformanceAgent |
| WCAG 2.2 AA violations | 0 critical | FE sign-off | A11yUXAgent |
| TypeScript errors | 0 | CI gate | ComponentDeveloper |

---

← [Patterns](patterns.md) | [Architecture →](architecture.md) | [Frameworks →](frameworks.md)
