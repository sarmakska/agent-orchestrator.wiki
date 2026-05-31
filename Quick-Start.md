# Quick Start

```bash
git clone https://github.com/sarmakska/agent-orchestrator.git
cd agent-orchestrator && pnpm install
docker compose up -d postgres redis
cp .env.example .env && pnpm migrate
pnpm dev
```

This starts:

- API on `http://localhost:4000`
- Inspector on `http://localhost:3000`
- Postgres on `:5432` and Redis on `:6379` (from docker compose)

Two example graphs, `research-swarm` and `triage`, are registered at start-up.

## No services? Run offline

Leave `DATABASE_URL`, `REDIS_URL`, and `SARMALINK_API_KEY` unset. The API uses an in-memory store, executes runs in-process, and the LLM adapter returns deterministic offline output. This is the same path the test suite uses, so you can explore the whole flow with nothing but Node installed.

## Define a graph

Graphs live under `apps/api/examples` and are registered in `apps/api/src/graphs/index.ts`. To add your own, create a file that builds a graph and register it:

```ts
// apps/api/examples/my-flow/graph.ts
import { graph } from '../../src/graph/definition.js'

export const myFlow = graph('my-flow')
  .node('plan',      { agent: 'supervisor', llm: 'sarmalink' })
  .node('search',    { agent: 'pipeline',   tools: ['web_search'] })
  .node('summarise', { agent: 'pipeline',   llm: 'sarmalink' })
  .edge('plan', 'search')
  .edge('search', 'summarise')
  .budget({ tokens: 10000, tools: 50, wallClockSec: 120 })
```

```ts
// apps/api/src/graphs/index.ts
import { register } from '../graph/executor.js'
import { myFlow } from '../../examples/my-flow/graph.js'
register(myFlow)
```

## Trigger a run

```bash
curl -X POST http://localhost:4000/runs \
  -H "Content-Type: application/json" \
  -d '{"graph":"my-flow","input":{"topic":"mediasoup vs LiveKit"}}'
```

Response: `{"id":"...","status":"started"}` with HTTP `202 Accepted`.

## Watch it execute

Open `http://localhost:3000` for the run list, then click a run id to open the detail view. The agent graph is drawn as SVG with executed nodes highlighted, and the per-step trace is listed below it. Both refresh every two seconds.

## Replay from any step

```bash
curl -X POST http://localhost:4000/runs/<run-id>/replay \
  -H "Content-Type: application/json" \
  -d '{"fromStep": 2}'
```

This creates a new run that rehydrates context from the checkpoint at step 2 and resumes the walk, skipping the nodes that already ran. Useful for debugging: change a tool implementation, replay, and see if behaviour changes.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness and version |
| GET | `/graphs` | All registered graph shapes |
| GET | `/graphs/:name` | One graph shape (used by the inspector) |
| POST | `/runs` | Start a run |
| GET | `/runs` | List runs |
| GET | `/runs/:id` | One run |
| GET | `/runs/:id/trace` | The run's trace events |
| POST | `/runs/:id/replay` | Replay from a checkpointed step |
