# Budgets and Tracing

## Budgets

A graph declares its limits once, and the executor enforces them across the whole run through a single `RunBudget`. There are four kinds of limit:

- **tokens**: total LLM tokens across the run.
- **tools**: total tool-call invocations across the run.
- **wallClockSec**: total wall-clock seconds before the run is aborted.
- **perTool**: optional per-tool call caps, enforced alongside the global tool cap.

```ts
.budget({ tokens: 50000, tools: 100, wallClockSec: 300, perTool: { web_search: 20 } })
```

### How enforcement works

Every LLM call charges its token usage, and every tool call charges one against the tool budget, before the tool handler runs. The wall-clock budget is checked at the start of each node. When any limit is breached the `RunBudget` aborts its `AbortSignal`, which cancels in-flight LLM and tool calls, throws a `BudgetExceededError`, and lands the run in `budget_exceeded`. This is the difference between a soft limit that logs a warning and a hard limit that actually stops a runaway loop.

A swarm node with `concurrency: 3` runs three LLM passes, so it charges roughly three times the tokens of a single pass. Size the token budget accordingly, or reduce concurrency.

## MCP tools

Tools surfaced over the Model Context Protocol register through `registerMcpTool` and live in the same registry as built-in tools:

```ts
import { z } from 'zod'
import { registerMcpTool } from '../../src/tools/mcp.js'

registerMcpTool({
  name: 'mcp_lookup',
  description: 'Look up a record on the MCP server',
  schema: z.object({ id: z.string() }),
  serverUrl: 'https://mcp.internal/rpc',
})
```

Because MCP tools share the registry and the same `callTool` path, they are charged against the same tool budget as built-in tools. An agent cannot dodge the cap by routing through MCP, and a budget breach aborts before the call leaves the box.

## OpenTelemetry tracing

The executor wraps every run, node, LLM call, and tool call in an OpenTelemetry span. Token counts and the MCP flag are attached as span attributes, and exceptions are recorded on the span.

Set the exporter endpoint to ship spans over OTLP/HTTP:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=agent-orchestrator
```

Point that at any OTLP-compatible collector (for example the OpenTelemetry Collector, Jaeger, Tempo, or a hosted backend). When the endpoint is unset, spans are still created in-process so the code path is identical, but nothing is shipped off the box. This keeps tests and offline development free of a tracing dependency while production deployments get full distributed traces.

## Trace events versus spans

These are two complementary views. Trace **events** are rows in the `traces` table (`enter`, `exit`, `error`, `replay`) that the inspector reads and that survive in Postgres for after-the-fact debugging. Trace **spans** are the OpenTelemetry signal for live distributed tracing. The first is your durable audit trail; the second plugs into your existing observability stack.
