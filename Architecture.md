# Architecture

```mermaid
graph TD
  C[Client SDK] --> API[Fastify API]
  API --> EX[Graph Executor]
  EX --> R[Tool Registry]
  R --> T1[builtin: web_search]
  R --> T2[builtin: sql]
  R --> T3[your tools]
  EX --> LLM[LLM provider]
  EX --> S[(Postgres state)]
  EX --> Q[Redis BullMQ]
  S --> I[Inspector UI]
  Q --> EX

  classDef ext fill:#a78bfa,stroke:#a78bfa,color:#fff
  class LLM ext
```

## Database schema

```mermaid
erDiagram
  RUNS ||--o{ TRACES : has
  RUNS ||--o{ CHECKPOINTS : has
  RUNS {
    uuid id
    text graph
    text status
    jsonb input
    jsonb output
    timestamp started_at
    timestamp finished_at
    int budget_tokens
    int budget_tools
    int budget_wall_sec
    int tokens_used
    int tools_used
  }
  TRACES {
    uuid id
    uuid run_id
    int step
    text node
    text kind
    jsonb payload
    int duration_ms
  }
  CHECKPOINTS {
    uuid id
    uuid run_id
    int step
    jsonb state
    timestamp created_at
  }
```

## Why each piece

**Postgres + Drizzle** for state because it survives process crashes and gives you SQL access to inspect runs. SQLite would be simpler but multi-instance deployments need a shared database.

**Redis + BullMQ** for queueing because the executor pulls work from the queue and writes checkpoints to Postgres. Workers can be restarted, scaled horizontally, and resume work without coordination.

**Trace events on every step** because debugging an agent failure six hours later requires the full sequence of decisions. Logs are not enough.

**Hard budgets via AbortController** because soft limits get ignored. The executor cancels mid-run when budgets are breached.

**Next.js inspector** because a CLI can show you the same data, but visual graphs help you spot loops, dead ends, and budget hogs at a glance.
