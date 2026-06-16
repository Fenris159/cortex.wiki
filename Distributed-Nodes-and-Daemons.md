# Distributed Nodes and Daemons

CortexPrism has two operational layers beyond the main process: local daemons and distributed nodes.

## Local Daemon Supervisor

The supervisor manages three background processes:

| Process | Socket | Purpose |
|---|---|---|
| Validator | `/tmp/cortex/validator.sock` | Approves or rejects tool intents through policy validation. |
| Executor | `/tmp/cortex/executor.sock` | Executes approved tool calls. |
| Scheduler | `/tmp/cortex/scheduler.sock` | Runs cron jobs and memory consolidation. |

Commands:

```bash
cortex daemon start
cortex daemon stop
cortex daemon restart
cortex daemon run
cortex daemon status
```

`cortex chat` and `cortex serve` call `ensureDaemons()` and can auto-start required daemons.

Supervisor behavior:

- Auto-restart crashed daemons.
- Exponential backoff with an upper bound.
- Graceful `SIGINT` and `SIGTERM` handling.
- Fail-closed validation behavior when validation is unavailable.

## Scheduled Jobs

The scheduler persists jobs in SQLite and supports cron-like execution with retry behavior.

```bash
cortex jobs
```

Use scheduled jobs for recurring maintenance, memory consolidation, or agent workflows that should run outside interactive sessions.

## Distributed Nodes

CortexPrism supports a Hub/Node architecture. A Hub coordinates remote Cortex Nodes over secure WebSocket connections.

Capabilities include:

- Node registration and token-based authentication.
- Heartbeat and acknowledgement protocol.
- CPU, memory, and disk metrics.
- Capability tiers for controlled remote execution.
- REST and Web UI surfaces for node management.
- Prometheus metrics families for node operations.

Commands include:

```bash
cortex node register
cortex node list
cortex node show <id>
cortex node deregister <id>
cortex node rekey <id>
cortex node connect
```

## Capability Tiers

| Tier | Purpose |
|---|---|
| `root` | Full tool access for trusted nodes. |
| `sudo` | Scoped commands through sudoers-like restrictions. |
| `unprivileged` | Read-only and limited home-directory writes. |

Validation layers for nodes:

1. Tier tool allow-list.
2. Tier command restrictions.
3. Tier path restrictions.
4. Cross-cutting policy rules.

Primary files:

- `src/hub/node-registry.ts`
- `src/hub/ws-node.ts`
- `src/hub/capability-tiers.ts`
- `deploy/cortex-node@.service`

## Systemd Node Deployment

The repository includes `deploy/cortex-node@.service` as a systemd unit template. Node deployments commonly need:

- `CORTEX_NODE_TOKEN`
- `CORTEX_HUB_ENDPOINT`
- `CORTEX_NODE_TIER`

Use unprivileged tiers unless a node explicitly needs elevated access.
