# Roadmap

## Shipped (1.0.0)

- [x] Typed graph DSL
- [x] Postgres-backed durable state via Drizzle ORM
- [x] Trace events per step
- [x] Checkpoints for replay
- [x] Hard token / tool / wall-clock budgets
- [x] Supervisor / swarm / pipeline agent patterns
- [x] Next.js inspector with run list
- [x] Replay endpoint
- [x] SarmaLink-AI default LLM provider

## Planned

- [ ] Per-tool rate limits
- [ ] Cost dashboard in inspector (£ per run, per node, per tool)
- [ ] OpenTelemetry trace export
- [ ] Visual graph view in inspector
- [ ] CLI: `orchestrator runs ls / inspect / replay`
- [ ] Streaming tool results (long-running tools surface progress)
- [ ] Helm chart for k8s deployment

## Won't ship

- Visual graph editor (define graphs in code)
- Hosted SaaS (run it yourself)
- Plugin marketplace (use git for distribution)

## Contribute

PRs welcome. Pick from "Planned", open an issue, fork, branch, PR.

I will not merge:

- ORM swaps (Drizzle stays)
- Sync executors (durability requires async)
- Anything that breaks the OpenAI-compatible LLM adapter contract

Releases: see [GitHub Releases](https://github.com/sarmakska/agent-orchestrator/releases).
