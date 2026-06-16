# CortexPrism Wiki

CortexPrism is an open-source agentic harness written in TypeScript for Deno. It hosts AI agents with multi-provider LLM access, tool use, sandboxed code execution, persistent memory, reflection, model routing, a web UI, a plugin marketplace, and layered security.

This wiki is organized for users, operators, plugin authors, and contributors. It combines the public documentation at `cortexprism.io`, the repository documentation, and the current source layout.

## Start Here

- [[Getting Started|Getting-Started]]: install CortexPrism, run the setup wizard, and start your first chat.
- [[Configuration|Configuration]]: provider settings, environment variables, data directories, and model routing.
- [[CLI Reference|CLI-Reference]]: common `cortex` commands and development tasks.
- [[Architecture Overview|Architecture-Overview]]: system boundaries, major subsystems, and request flow.
- [[Contributing|Contributing]]: development setup, code conventions, pull requests, and release workflow.

## What CortexPrism Provides

- Interactive streaming chat through Anthropic, OpenAI, Google Gemini, Mistral, Groq, DeepSeek, OpenRouter, xAI, Together AI, AWS Bedrock, Cohere, and Ollama.
- Agent tools for file access, shell execution, web search, code execution, Git, GitHub, sub-agents, workspace operations, and plugins.
- Sandboxed code execution with Docker or subprocess fallback, plus an LLM-assisted auto-fix loop for failed runs.
- Five-tier memory with episodic, semantic, archival, reflection, and ephemeral context, retrieved through hybrid FTS5 keyword search and vector similarity.
- Parallax security: policy validation before every tool execution, encrypted credential vault, sandboxing, and Cortex Lens audit trails.
- Built-in HTTP server, REST API, WebSocket streaming, and web UI for chat, editor, Git, GitHub, code runner, memory, jobs, sessions, agents, plugins, marketplace, analytics, logs, and settings.
- Plugin architecture supporting ESM, MCP, and WASM plugins with lifecycle hooks, permissions, marketplace distribution, and generated settings UI.

## Wiki Map

### User Guides

- [[Getting Started|Getting-Started]]
- [[Configuration|Configuration]]
- [[CLI Reference|CLI-Reference]]
- [[Web UI and API|Web-UI-and-API]]
- [[Operations and Security|Operations-and-Security]]

### Architecture

- [[Architecture Overview|Architecture-Overview]]
- [[Agent Loop and Tools|Agent-Loop-and-Tools]]
- [[Memory and Reflection|Memory-and-Reflection]]
- [[Databases and Storage|Databases-and-Storage]]
- [[Model Routing and Providers|Model-Routing-and-Providers]]
- [[Distributed Nodes and Daemons|Distributed-Nodes-and-Daemons]]

### Extending CortexPrism

- [[Plugin System|Plugin-System]]
- [[Plugin Development|Plugin-Development]]
- [[Marketplace Publishing|Marketplace-Publishing]]

### Project

- [[Contributing|Contributing]]
- [[Troubleshooting|Troubleshooting]]

## Primary Sources

- Public quickstart: https://cortexprism.io/getting-started
- Public docs: https://cortexprism.io/docs/
- Repository overview: `README.md`
- Architecture reference: `docs/ARCHITECTURE.md`
- Plugin docs: `docs/plugins/`
- Contribution guide: `CONTRIBUTING.md`
- Current task and version metadata: `deno.json`, `VERSION`
