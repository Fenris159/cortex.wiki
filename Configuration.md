# Configuration

CortexPrism uses a JSON config file plus environment variables. The default config path is `~/.cortex/config.json`.

## Config Resolution

Configuration can be selected in three ways:

1. `--config` or `-c` CLI flag.
2. `CORTEX_CONFIG` environment variable.
3. Default path: `~/.cortex/config.json`.

The data directory defaults to `~/.cortex/data/` and can be overridden with `CORTEX_DATA_DIR` or the CLI data directory option where supported.

## Minimal Config

```json
{
  "version": 1,
  "defaultProvider": "anthropic",
  "providers": {
    "anthropic": {
      "kind": "anthropic",
      "model": "claude-sonnet-4-20250514",
      "apiKey": "sk-ant-..."
    }
  },
  "agent": {
    "name": "Cortex",
    "maxTurns": 50,
    "streamOutput": true,
    "enableReflection": true
  },
  "router": {
    "enabled": false,
    "confidenceThreshold": 0.7,
    "cascade": []
  }
}
```

## Supported Providers

| Provider | `kind` | Notes |
|---|---|---|
| Anthropic | `anthropic` | Claude models through Anthropic SDK and SSE streaming. |
| OpenAI | `openai` | Native OpenAI API. |
| Google Gemini | `google` | Google Generative AI SDK. |
| Mistral | `mistral` | OpenAI-compatible Mistral endpoint. |
| Groq | `groq` or compatible config | Ultra-fast OpenAI-compatible inference. |
| DeepSeek | `deepseek` | OpenAI-compatible DeepSeek Chat and Reasoner. |
| OpenRouter | `openrouter` | OpenAI-compatible access to many model families. |
| xAI | `xai` | OpenAI-compatible Grok API. |
| Together AI | `together` | OpenAI-compatible open model hosting. |
| AWS Bedrock | `bedrock` | AWS Bedrock Converse API. |
| Cohere | `cohere` | Native Cohere v2 API. |
| Ollama | `ollama` | Local model server, no API key required. |

## Provider Examples

OpenAI-compatible provider:

```json
{
  "groq": {
    "kind": "openai",
    "model": "llama-3.3-70b-versatile",
    "apiKey": "gsk_...",
    "baseUrl": "https://api.groq.com/openai/v1"
  }
}
```

AWS Bedrock:

```json
{
  "bedrock": {
    "kind": "bedrock",
    "model": "anthropic.claude-3-5-sonnet-20240620-v1:0",
    "apiKey": "AKIA...",
    "secretKey": "...",
    "baseUrl": "us-east-1"
  }
}
```

Ollama:

```json
{
  "ollama": {
    "kind": "ollama",
    "model": "llama3.2",
    "baseUrl": "http://localhost:11434"
  }
}
```

## Environment Variables

| Variable | Purpose | Default |
|---|---|---|
| `CORTEX_CONFIG` | Path to config file. | `~/.cortex/config.json` |
| `CORTEX_DATA_DIR` | Data directory override. | `~/.cortex/data/` |
| `CORTEX_VAULT_KEY` | Vault encryption passphrase. | None |
| `OPENAI_API_KEY` | OpenAI API key fallback. | None |
| `ANTHROPIC_API_KEY` | Anthropic API key fallback. | None |
| `GOOGLE_API_KEY` | Google AI API key fallback. | None |
| `GITHUB_TOKEN` | GitHub CLI, tools, and Web UI integration. | None |

Never commit API keys or vault passphrases. Prefer environment variables, `cortex vault`, or local untracked config.

## Agent Settings

| Field | Purpose |
|---|---|
| `agent.name` | Agent name used in system prompts and UI. |
| `agent.maxTurns` | Maximum turns before a session auto-closes. |
| `agent.streamOutput` | Enables token streaming in chat. |
| `agent.enableReflection` | Enables post-turn self-assessment and reflection memory. |

## Model Router

CortexPrism can wrap providers in a router that decides which model should answer a prompt.

Cascade routing starts with a cheaper model and escalates when confidence is below a threshold:

```json
{
  "router": {
    "enabled": true,
    "strategy": "cascade",
    "confidenceThreshold": 0.7,
    "cascade": [
      { "provider": "ollama", "model": "llama3.2:3b" },
      { "provider": "anthropic", "model": "claude-haiku-4-5" }
    ]
  }
}
```

Threshold routing scores prompt complexity before generation:

```json
{
  "router": {
    "enabled": true,
    "strategy": "threshold",
    "confidenceThreshold": 0.5,
    "threshold": {
      "strongProvider": "anthropic",
      "strongModel": "claude-sonnet-4-5",
      "weakProvider": "ollama",
      "weakModel": "llama3.2:3b",
      "scorer": "heuristic"
    }
  }
}
```

## Data Directory Layout

```text
~/.cortex/
├── config.json
└── data/
    ├── cortex.db
    ├── memory.db
    ├── lens.db
    ├── vault.db
    ├── plugins.db
    ├── sess_*.db
    ├── plugins/<plugin-name>/
    └── workspaces/<agent-id>/
```

See [[Databases and Storage|Databases-and-Storage]] for the role of each database.
