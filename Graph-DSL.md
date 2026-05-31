# Graph DSL

The DSL describes a workflow as nodes connected by edges. The executor walks the graph, dispatching each node to its agent.

## Basic shape

```ts
import { graph } from '../../src/graph/definition.js'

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
| `concurrency` | `number` | For `swarm` agents, the number of parallel branches |

## Agent kinds

**`pipeline`** runs one LLM pass when an `llm` is set, then invokes each declared tool in order. The default. Useful for "do A then B then C in order".

**`supervisor`** runs one LLM pass whose decision is exposed on the run context, so conditional edges can branch on it. Useful for routing nodes.

**`swarm`** runs `concurrency` parallel LLM passes and merges the results. Useful for parallel research and multi-perspective analysis. Remember that each branch charges against the same token budget.

## Edges

```ts
.edge('a', 'b')                                   // unconditional
.edge('a', 'b', (ctx) => ctx.input?.confidence > 0.8)  // conditional
```

The executor only follows edges whose `when` predicate (if any) returns truthy, and a node runs only once all of its upstream nodes have run.

## Budgets

```ts
.budget({
  tokens: 10000,                  // total LLM tokens across the run
  tools: 50,                      // total tool calls across the run
  wallClockSec: 120,              // total wall-clock seconds
  perTool: { web_search: 20 },    // optional per-tool call caps
})
```

Budgets are hard limits. Every LLM and tool call is charged, and a breach aborts the run with status `budget_exceeded`. See [Budgets-and-Tracing](Budgets-and-Tracing) for the enforcement mechanism.

## Registering

After defining a graph, call `register(myGraph)` in `apps/api/src/graphs/index.ts` to add it to the registry. The API looks graphs up by name when starting a run, and the inspector reads `GET /graphs/:name` to draw the topology.
