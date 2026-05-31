# Architecture

A small pnpm monorepo with two apps. `apps/api` is the Fastify control plane and the graph executor. `apps/inspector` is a Next.js UI that reads run state and draws the agent graph.

```mermaid
graph TD
  C[Client] --> API[Fastify API]
  API --> Q[Redis BullMQ queue]
  Q --> W[Run worker]
  W --> EX[Graph executor]
  EX --> AG[Agent dispatch]
  AG --> LLM[LLM adapter]
  AG --> R[Tool registry]
  R --> BI[built-in tools]
  R --> MCP[MCP tools]
  EX --> B[RunBudget]
  EX --> S[(Postgres state)]
  EX --> OT[OpenTelemetry spans]
  S --> I[Inspector UI]

  classDef ext fill:#a78bfa,stroke:#a78bfa,color:#fff
  class LLM,OT ext
```

## Run lifecycle

1. A client posts to `POST /runs` naming a registered graph and an input payload.
2. The API writes a `runs` row and enqueues the run. With `REDIS_URL` set the job goes to BullMQ; without it the run executes in-process.
3. The executor walks the graph from its entry nodes. For each node it writes an `enter` trace event, dispatches to the agent kind, then writes an `exit` event and a checkpoint.
4. Every LLM and tool call is charged against the run's `RunBudget`. A breach aborts the run through an `AbortSignal` and sets status `budget_exceeded`.
5. When the walk completes the run lands in `completed` with its output. Failures land in `failed` with the error recorded on the run and in the trace.

## Components

- **Graph DSL** (`src/graph/definition.ts`): nodes, edges, budgets, and `toShape()` for the inspector.
- **Executor** (`src/graph/executor.ts`): dependency-ordered walk, checkpointing, replay-from-checkpoint, and OpenTelemetry spans.
- **Agents** (`src/graph/agents.ts`): supervisor, swarm, and pipeline dispatch, calling the LLM adapter and the tool registry.
- **Budgets** (`src/budgets`): `RunBudget` owns the `AbortController`; `TokenBudget` and `ToolBudget` are the counters; `ToolBudget` also enforces per-tool caps.
- **Tools** (`src/tools`): a Zod-validated registry shared by built-in and MCP tools, charged against the run budget before the handler runs.
- **State** (`src/state`): `StateStore` contract with a Postgres store (durable default) and an in-memory store (tests, offline), selected from `DATABASE_URL`.
- **Queue** (`src/queue`): BullMQ enqueue and worker with a retry policy, in-process fallback when Redis is absent.
- **Telemetry** (`src/telemetry`): OpenTelemetry Node SDK, exporting over OTLP/HTTP when an endpoint is configured.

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
    uuid replay_of
    int replay_from_step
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

The `replay_of` and `replay_from_step` columns on `runs` record replay lineage: a replay run points back at the original and the step it resumed from.

## Why each piece

**Postgres + Drizzle** for state because it survives process crashes and gives SQL access to inspect runs. SQLite would be simpler but multi-instance deployments need a shared database. An in-memory store backs the test suite.

**Redis + BullMQ** for queueing so workers can be restarted and scaled horizontally, and so failed runs retry with exponential backoff for free.

**Trace events on every step** because debugging an agent failure six hours later requires the full sequence of decisions. Logs are not enough.

**Hard budgets via AbortSignal** because soft limits get ignored. The executor cancels in-flight LLM and tool calls the moment a budget is breached.

**OpenTelemetry** because it is the standard tracing surface. Spans for every run, node, LLM call, and tool call ship to whatever backend you already run.

**Next.js inspector** because a CLI can show you the same data, but a drawn graph helps you spot loops, dead ends, and budget hogs at a glance.
