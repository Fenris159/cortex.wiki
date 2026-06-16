# Model Routing and Providers

CortexPrism abstracts LLM providers behind one interface and can optionally route prompts across multiple models.

## Provider Interface

All providers implement the `LLMProvider` interface:

```typescript
interface LLMProvider {
  readonly name: string;
  readonly defaultModel: string;
  complete(options: CompletionOptions): Promise<CompletionResult>;
  stream(options: CompletionOptions): AsyncIterable<CompletionChunk>;
}
```

Primary files:

- `src/llm/router.ts`
- `src/llm/anthropic.ts`
- `src/llm/openai.ts`
- `src/llm/openai-compatible.ts`
- `src/llm/google.ts`
- `src/llm/mistral.ts`
- `src/llm/groq.ts`
- `src/llm/deepseek.ts`
- `src/llm/openrouter.ts`
- `src/llm/xai.ts`
- `src/llm/together.ts`
- `src/llm/bedrock.ts`
- `src/llm/cohere.ts`
- `src/llm/ollama.ts`

## Provider Notes

| Provider | Notes |
|---|---|
| Anthropic | Claude models, server-sent event streaming. |
| OpenAI | Native OpenAI chat/completion streaming. |
| OpenAI-compatible | Shared base for providers that expose OpenAI-style APIs. |
| Google | Gemini SDK and streaming support. |
| Mistral | Mistral API through OpenAI-compatible behavior. |
| Groq | Fast OpenAI-compatible inference. |
| DeepSeek | Chat and reasoning models. |
| OpenRouter | Access to many third-party models. |
| xAI | Grok models through OpenAI-compatible API. |
| Together AI | Hosted open models. |
| AWS Bedrock | AWS Converse API. |
| Cohere | Native Cohere v2 API. |
| Ollama | Local model runtime and local embeddings. |

## Cascade Router

The cascade router tries a cheaper or smaller model first, estimates confidence, then escalates if confidence is below threshold.

```json
{
  "router": {
    "enabled": true,
    "strategy": "cascade",
    "confidenceThreshold": 0.7,
    "cascade": [
      { "provider": "ollama", "model": "llama3.2:3b" },
      { "provider": "ollama", "model": "llama3.1:8b" },
      { "provider": "anthropic", "model": "claude-sonnet-4-20250514" }
    ]
  }
}
```

Confidence estimation uses signals such as hedging, vagueness, repetition, specificity, and response length.

## Threshold Router

The threshold router scores prompt complexity before generation and routes to a strong or weak model.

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

Complexity signals include code blocks, question length, and reasoning keywords.

## Metrics

Routers expose decision and savings metrics through `router.getMetrics()`. These metrics can be surfaced in analytics and observability views.

## Choosing a Setup

- Use a single cloud provider for simplicity.
- Use Ollama for local privacy or offline development.
- Use cascade routing to reduce cost while preserving answer quality.
- Use threshold routing when prompt complexity is a better predictor than post-response confidence.
- Keep at least one high-quality fallback model for complex tool-heavy sessions.
