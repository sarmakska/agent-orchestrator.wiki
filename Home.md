# agent-orchestrator

Multi-agent workflows with deterministic replay, durable state, and tool budgets.

Built by [Sarma Linux](https://sarmalinux.com). MIT licence.

---

## What this is

Most agent frameworks are demos with delusions of grandeur. They fall over the moment a tool times out or a model hallucinates a parameter. This orchestrator is built around the assumption that everything will fail, repeatedly, and that you need to debug what your agents did six hours after the fact.

Workflows are typed graphs. State is durable in Postgres. Every step writes a trace event that can be replayed deterministically. Agents have explicit tool, token, and wall-clock budgets, all enforced. It supports supervisor, swarm, and pipeline patterns, and ships with a web inspector to walk runs step by step.

## Who this is for

- Teams shipping multi-step agent pipelines that must survive process crashes.
- Engineers who have been burned by black-box orchestrators at 2am.
- Anyone who needs audit trails and deterministic replay for LLM workflows.

## How it fits together

The system is a small pnpm monorepo with two apps. `apps/api` is the Fastify control plane and the executor. `apps/inspector` is a Next.js UI that reads run state. State lives in Postgres through Drizzle ORM, and node execution is distributed through a Redis BullMQ queue.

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

A run moves through a clear lifecycle. The API accepts a start request naming a registered graph and an input payload. It writes a `runs` row and enqueues the entry node. A worker pulls the node from the queue, runs the agent, records a trace event, writes a checkpoint, then enqueues the next node according to the graph edges. Budgets are checked on every step. When a token, tool-call, or wall-clock limit is breached the executor aborts mid-run through an `AbortController` and the run lands in `budget_exceeded`. The full data model, including the `runs`, `traces`, and `checkpoints` tables, is documented on the [Architecture](Architecture) page.

## Why these choices

Postgres plus Drizzle is the state store because it survives process crashes and gives you SQL access to inspect runs after the fact. SQLite would be simpler, but multi-instance deployments need a shared database. Redis with BullMQ handles queueing so that workers can be restarted and scaled horizontally without coordination. Trace events are written on every step because debugging an agent failure hours later requires the full sequence of decisions, and logs alone are not enough. Budgets are hard limits enforced through an `AbortController` because soft limits get ignored in practice.

## Real-world examples

### Research swarm

A common pattern is a supervisor that plans, a pipeline that gathers, a swarm that analyses in parallel, and a pipeline that summarises.

```ts
import { graph, register } from '@sarmalinux/agent-orchestrator-api'

export const research = graph('research-swarm')
  .node('plan',      { agent: 'supervisor', llm: 'sarmalink' })
  .node('search',    { agent: 'pipeline',   tools: ['web_search'] })
  .node('analyse',   { agent: 'swarm',      llm: 'sarmalink', concurrency: 3 })
  .node('summarise', { agent: 'pipeline',   llm: 'sarmalink' })
  .edge('plan', 'search')
  .edge('search', 'analyse')
  .edge('analyse', 'summarise')
  .budget({ tokens: 50000, tools: 100, wallClockSec: 300 })

register(research)
```

Trigger it over HTTP and watch it in the inspector:

```bash
curl -X POST http://localhost:4000/runs \
  -H "Content-Type: application/json" \
  -d '{"graph":"research-swarm","input":{"topic":"mediasoup vs LiveKit in 2026"}}'
```

### Conditional routing

Edges take an optional predicate, so you can branch on run context. The executor only follows edges whose `when` predicate returns truthy.

```ts
graph('triage')
  .node('classify', { agent: 'supervisor', llm: 'sarmalink' })
  .node('refund',   { agent: 'pipeline',   tools: ['stripe_refund'] })
  .node('escalate', { agent: 'pipeline' })
  .edge('classify', 'refund',   (ctx) => ctx.intent === 'refund')
  .edge('classify', 'escalate', (ctx) => ctx.intent !== 'refund')
  .budget({ tokens: 8000, tools: 10, wallClockSec: 60 })
```

### Authoring a tool

Tools are registered with a Zod schema, so arguments are validated before the handler runs. Reference a tool by name from any node.

```ts
import { tool } from '@sarmalinux/agent-orchestrator-api'
import { z } from 'zod'

export const stripeRefund = tool('stripe_refund', {
  description: 'Refund a Stripe charge by ID',
  schema: z.object({ chargeId: z.string(), amountPence: z.number().int() }),
  handler: async ({ chargeId, amountPence }) => {
    // call Stripe...
    return { refundId: 're_...' }
  },
})
```

### Replay for debugging

Replay reconstructs a run from a checkpointed step. Change a tool implementation, replay from the step before it ran, and confirm the new behaviour without re-running the whole graph.

```bash
curl -X POST http://localhost:4000/runs/<run-id>/replay \
  -H "Content-Type: application/json" \
  -d '{"fromStep": 3}'
```

## Troubleshooting

**`pnpm migrate` fails to connect.** The migration step needs Postgres running and reachable. Start the services first with `docker compose up -d postgres redis`, confirm Postgres is listening on `:5432`, and check that `DATABASE_URL` in your `.env` matches the compose configuration.

**Runs stay in `queued` and never progress.** The executor pulls work from Redis. If nothing advances, Redis is usually not reachable on `:6379` or no worker process is running. Confirm the queue container is up and that `pnpm dev` started the API and worker.

**A run ends in `budget_exceeded` sooner than expected.** Budgets are totals across the whole run, not per node. A swarm node with `concurrency: 3` multiplies tool and token consumption. Raise the relevant limit in `.budget(...)` or reduce concurrency.

**Tool calls throw a validation error.** Arguments are parsed against the tool's Zod schema before the handler runs. The error names the failing field. Align the arguments the agent produces with the schema, or relax the schema if the field is genuinely optional.

**The inspector shows no runs.** The inspector reads the same Postgres database as the API. Confirm both point at the same `DATABASE_URL` and that at least one run has been started against the API on `:4000`.

**`pnpm install` warns about ignored build scripts.** This is expected for native dependencies such as `esbuild` and `sharp` under pnpm. The build and tests do not require those scripts. Run `pnpm approve-builds` only if you need the native binaries.

## Wiki pages

- [Architecture](Architecture). Component diagram, database schema, and the reasoning behind each piece.
- [Quick-Start](Quick-Start). Clone, configure, run your first workflow, and replay it.
- [Graph-DSL](Graph-DSL). Node options, agent kinds, conditional edges, and budgets in detail.
- [Roadmap](Roadmap). What is shipped and what is next.

## Repository

[github.com/sarmakska/agent-orchestrator](https://github.com/sarmakska/agent-orchestrator)
