# Agent Loop and Tools

The agent loop is CortexPrism's central execution engine. It handles one complete user-to-agent exchange, including memory, model calls, tool execution, persistence, and reflection.

## Agent Turn Flow

```text
agentTurn(opts)
  1. retrieve relevant memory
  2. injectMemory(systemPrompt, hits)
  3. persistMessage(userMessage)
  4. repeat tool loop, up to MAX_TOOL_ROUNDS=8
     a. call LLM provider, streaming or complete
     b. parseToolCalls(response)
     c. validate each tool call through Parallax
     d. execute approved tools
     e. log tool_call events
     f. format tool results and re-prompt the model
  5. persistMessage(agentResponse)
  6. incrementTurn(sessionId)
  7. writeEpisodic(summary), fire-and-forget
  8. reflectOnTurn(), fire-and-forget when enabled
  9. log llm_call event
```

Primary implementation: `src/agent/loop.ts`.

## Agent Turn Inputs

| Option | Purpose |
|---|---|
| `userMessage` | User input for the turn. |
| `provider` | Active `LLMProvider` or router. |
| `model` | Model name. |
| `sessionDb` | Per-session SQLite database. |
| `sessionId` | Session identifier. |
| `systemPrompt` | Base prompt, usually augmented with memory. |
| `stream` | Whether to stream chunks. |
| `onChunk` | Streaming callback. |
| `registry` | Registered tools. |
| `toolContext` | Working directory, approval gate, and execution metadata. |
| `embedder` | Optional embedding provider for memory retrieval. |
| `enableReflection` | Whether to run post-turn reflection. |

## Tool Calls

Tool calls are parsed from model output using this shape:

```text
<tool_call>{"tool":"tool_name","args":{"key":"value"}}</tool_call>
```

The tool loop can continue for up to eight rounds. This allows multi-step plans such as searching, reading, executing code, interpreting output, and then producing a final response.

## Tool Registry

The tool registry lives in `src/tools/registry.ts`. Tool interfaces are defined in `src/tools/types.ts`.

Built-in tool areas include:

- File and workspace tools.
- Shell execution.
- Web search.
- Sandboxed code execution.
- Git and GitHub operations.
- Sub-agent spawning.
- Skill read/write operations.
- Node dispatch for distributed execution.
- Plugin-provided tools.

Every tool should define a clear schema, validate its inputs, return structured results, and surface useful error messages.

## Security Before Execution

Before a tool runs, `validateToolCall()` checks it against the Parallax security model:

1. Tool name policy.
2. Shell command policy for shell-like tools.
3. Domain policy for network-like tools.

Denied calls return an error to the agent. The tool does not execute. Policy checks and tool calls are logged to Cortex Lens.

## Sub-Agents

CortexPrism can spawn child agents for scoped or parallel work. Sub-agents are Deno child processes using a JSON-line stdin/stdout protocol.

| Type | Purpose | Tools | Max Turns |
|---|---|---|---|
| `explore` | Fast codebase search and structural answers. | Read-only file search and listing tools. | 6 |
| `general` | Complex multi-step tasks. | All available tools. | 12 |
| `plan` | Detailed execution plans. | Read-only file tools. | 8 |
| `code` | Code-writing and verification tasks. | Filesystem, shell, and code execution. | 10 |
| `research` | Web and repository research. | Web search plus read-only file tools. | 8 |

Primary files:

- `src/agent/sub-agent-types.ts`
- `src/tools/builtin/sub_agent.ts`
- `src/agent/sub-agent.ts`
- `src/processes/sub-agent-entry.ts`

## Meta-Cognition

`src/agent/metacog.ts` analyzes user messages and suggests delegation patterns. Examples:

- Complex code plus exploration: delegate to `explore` and `code` agents.
- Research with independent subtasks: parallelize with `research` agents.
- Destructive multi-step work: plan first with a `plan` agent.

These suggestions are injected into the agent prompt to guide tool use.

## Adding a Built-In Tool

1. Create `src/tools/builtin/your_tool.ts` and implement the `Tool` interface.
2. Register it in `src/cli/chat.ts`.
3. Register it in `src/server/ws.ts` if it should be available through WebSocket sessions.
4. Add policy rules when the tool executes commands, mutates files, reaches the network, or handles secrets.
5. Add tests or command-level verification for the new behavior.
