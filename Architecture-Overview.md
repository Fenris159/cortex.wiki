# Architecture Overview

CortexPrism is a single-process agentic harness with a CLI, REST API, WebSocket server, and web UI. Runtime state is persisted in SQLite databases using WAL mode through `@libsql/client`.

## High-Level Shape

```text
CLI / Web UI / REST / WebSocket
  -> agent/loop.ts
    -> memory retrieval and prompt injection
    -> LLM provider or router
    -> tool parsing
    -> Parallax validation
    -> tool execution or sandbox execution
    -> result re-prompt loop
    -> session persistence, Lens events, memory write, reflection
```

The core implementation is organized around these source areas:

| Path | Responsibility |
|---|---|
| `src/main.ts` | CLI entrypoint and command registration. |
| `src/cli/` | Individual command implementations. |
| `src/agent/` | Agent loop, prompts, reflection, sub-agents, meta-cognition. |
| `src/llm/` | Provider implementations and model router. |
| `src/memory/` | Memory storage, retrieval, embeddings, and injection. |
| `src/tools/` | Tool registry, tool execution, built-in tools. |
| `src/security/` | Policy engine, Parallax validator, vault. |
| `src/sandbox/` | Docker/subprocess/gVisor code execution and auto-fix. |
| `src/server/` | HTTP server, REST routes, WebSocket handling, web UI. |
| `src/processes/` | Validator, executor, scheduler, and supervisor processes. |
| `src/db/` | Migrations, session storage, Lens audit log. |
| `src/plugins/` | Plugin loader, manager, isolation, UI integration. |
| `src/workspace/` | Git workspaces, GitHub client, path protection. |
| `src/hub/` | Distributed node registry and WebSocket node protocol. |
| `src/pipeline/` | Ten-stage hook pipeline. |
| `src/mcp/` | MCP server support. |
| `src/tui/` | Full-screen terminal UI. |
| `src/workflow/` | Workflow DSL engine. |
| `src/eval/` | Evaluation infrastructure. |
| `src/observability/` | Metrics and traces. |

## Core Data Flow

1. User input enters through the CLI, Web UI, REST API, or WebSocket.
2. The agent loop retrieves relevant memories and builds the system prompt.
3. The active provider or router sends the prompt to an LLM.
4. Model output may include tool calls in the expected tool-call format.
5. Tool calls pass through the Parallax validation gate.
6. Approved tool calls execute locally, through a daemon, in a sandbox, or through a plugin.
7. Tool results are returned to the model for additional reasoning, up to the tool-round limit.
8. Final output is streamed or returned to the caller.
9. Messages, tool events, policy decisions, memory writes, and reflection events are persisted.

## Major Subsystems

| Subsystem | Summary |
|---|---|
| Agent loop | Coordinates memory injection, LLM calls, tool calls, persistence, reflection, and audit logging. |
| Tool system | Extensible `ToolRegistry` with built-ins and plugin-provided tools. |
| Memory | Hybrid FTS5 and vector retrieval with decay scoring across multiple tiers. |
| LLM layer | Unified provider interface plus cascade and threshold routing strategies. |
| Security | Policy rules, validator daemon, vault encryption, sandboxing, and audit logs. |
| Sandbox | Isolated code execution through Docker or subprocess fallback, with auto-fix support. |
| Server | Web UI, REST API, and WebSocket streaming for interactive use. |
| Daemons | Background validator, executor, and scheduler managed by a supervisor. |
| Plugins | ESM, MCP, and WASM extensions with lifecycle hooks and declared capabilities. |
| Workspaces | Per-agent and global Git workspaces with path traversal protection. |
| Distributed nodes | Hub/node architecture with capability tiers and secure WebSocket communication. |

## Pipeline Hooks

The pipeline manager supports ten hook stages:

```text
pre-assess -> post-assess -> pre-reason -> post-reason -> pre-tool -> post-tool -> pre-reflect -> post-reflect -> pre-output -> post-output
```

Built-in hooks include injection guard, summarization, loop detection, content safety, tool-output sandboxing, pre-completion checklist, cost tracking, and audit logging.

## Architectural Principles

- Use a single TypeScript/Deno runtime for low operational overhead.
- Persist important state in local SQLite databases with WAL mode.
- Gate tools before execution rather than trusting model output.
- Keep tools extensible through a registry and plugin system.
- Keep memories retrievable with both lexical and semantic matching.
- Favor auditable operations through Lens events and vault access logs.

## Deep Dives

- [[Agent Loop and Tools|Agent-Loop-and-Tools]]
- [[Memory and Reflection|Memory-and-Reflection]]
- [[Operations and Security|Operations-and-Security]]
- [[Databases and Storage|Databases-and-Storage]]
- [[Model Routing and Providers|Model-Routing-and-Providers]]
- [[Distributed Nodes and Daemons|Distributed-Nodes-and-Daemons]]
