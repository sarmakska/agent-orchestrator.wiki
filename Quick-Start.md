# Quick Start

```bash
git clone https://github.com/sarmakska/agent-orchestrator.git
cd agent-orchestrator
pnpm install
docker compose up -d postgres redis
cp .env.example .env
pnpm migrate
pnpm dev
```

This starts:
- API on `http://localhost:4000`
- Inspector on `http://localhost:3000`
- Postgres on `:5432`
- Redis on `:6379`

## Define a graph

Create `examples/research-swarm/graph.ts`:

```ts
import { graph, register } from '@sarmalinux/agent-orchestrator-api'

export const research = graph('research-swarm')
  .node('plan', { agent: 'supervisor', llm: 'sarmalink' })
  .node('search', { agent: 'pipeline', tools: ['web_search'] })
  .node('summarise', { agent: 'pipeline', llm: 'sarmalink' })
  .edge('plan', 'search')
  .edge('search', 'summarise')
  .budget({ tokens: 10000, tools: 50, wallClockSec: 120 })

register(research)
```

## Trigger a run

```bash
curl -X POST http://localhost:4000/runs \
  -H "Content-Type: application/json" \
  -d '{"graph":"research-swarm","input":{"topic":"mediasoup vs LiveKit"}}'
```

Response: `{"id":"...","status":"started"}`

## Watch it execute

Open `http://localhost:3000` for the inspector. Your run appears with live status. Click into it to see per-step traces.

## Replay from any step

```bash
curl -X POST http://localhost:4000/runs/<run-id>/replay \
  -H "Content-Type: application/json" \
  -d '{"fromStep": 3}'
```

This creates a new run that starts from step 3's checkpointed state. Useful for debugging: change a tool implementation, replay, see if behaviour changes.
