# Graph DSL

The DSL describes a workflow as nodes connected by edges. The executor walks the graph, calling agents at each node.

## Basic shape

```ts
import { graph } from '@sarmalinux/agent-orchestrator-api'

const myGraph = graph('my-workflow')
  .node('a', { agent: 'pipeline' })
  .node('b', { agent: 'pipeline' })
  .edge('a', 'b')
  .budget({ tokens: 5000, tools: 20, wallClockSec: 60 })
```

## Node options

| Field | Type | Purpose |
|---|---|---|
| `agent` | `'supervisor' \| 'swarm' \| 'pipeline'` | How to run this node |
| `llm` | `string` | LLM provider key (default: `sarmalink`) |
| `tools` | `string[]` | Names of registered tools this node can call |
| `concurrency` | `number` | For `swarm` agents, parallel branches |

## Agent kinds

**`supervisor`** — One LLM call decides what comes next. Useful for routing nodes.

**`swarm`** — Multiple LLM calls in parallel, results merged. Useful for parallel research, multi-perspective analysis.

**`pipeline`** — Sequential steps within the node. The default. Useful for "do A then B then C in order".

## Edges

```ts
.edge('a', 'b')                      // unconditional
.edge('a', 'b', (ctx) => ctx.confidence > 0.8)  // conditional
```

The executor only follows edges whose `when` predicate (if any) returns truthy.

## Budgets

```ts
.budget({
  tokens: 10000,       // total LLM tokens across the run
  tools: 50,           // total tool calls
  wallClockSec: 120,   // total wall-clock seconds
})
```

Budgets are hard limits. The executor halts the run with status `budget_exceeded` when any limit is breached.

## Registering

After defining a graph, call `register(myGraph)` to add it to the in-memory registry. The API looks up graphs by name when starting a run.

For larger codebases, register all graphs in a single `graphs/index.ts` file and import it from `apps/api/src/index.ts`.
