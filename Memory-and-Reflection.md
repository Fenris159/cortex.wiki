# Memory and Reflection

CortexPrism uses a five-tier memory architecture to make agents aware of prior context without stuffing every previous message into the prompt.

## Memory Retrieval Flow

```text
retrieve(query, embedder)
  -> keywordSearch(query) over FTS5 tables
  -> vectorSearch(embed(query)) when embeddings exist
  -> merge candidates
  -> apply decay score
  -> sort descending
  -> inject top hits into the system prompt
```

Decay scoring uses an exponential half-life:

```text
score = raw_score * 2^(-age_days / half_life_days)
```

## Memory Tiers

| Tier | Storage | Persistence | Content |
|---|---|---|---|
| Ephemeral | In-memory | Session only | Current conversation context. |
| Episodic | `episodic_memory` | Cross-session | Turn summaries of user and assistant exchanges. |
| Semantic | `semantic_memory` | Long-term | Facts, preferences, and injected knowledge. |
| Archival | Compressed history | Permanent | Summarized older memory. |
| Reflection | `reflection_memory` | Permanent | LLM-extracted behavior and strategy patterns. |

## Retrieval Methods

- FTS5 keyword search over episodic and semantic memory.
- BM25 lexical ranking for keyword matches.
- Cosine similarity over stored embeddings when an embedder is configured.
- Decay scoring to reduce stale memory weight.
- Top-K injection into the prompt.

## Embedding Providers

| Provider | Backend | Use Case |
|---|---|---|
| `OllamaEmbedder` | Local Ollama embeddings endpoint. | Local-first deployments. |
| `OpenAIEmbedder` | OpenAI `text-embedding-3-small`. | Cloud semantic retrieval. |
| `StubEmbedder` | Deterministic hash. | Default fallback without external services. |

## Memory Injection

`src/memory/inject.ts` prepends selected memories to the system prompt, for example:

```text
--- Relevant Memory ---
[episodic] 2026-06-14: User: ... Assistant: ...
[semantic] CortexPrism uses SQLite WAL mode
---
```

This gives the model targeted context without loading entire sessions.

## Reflection

After a turn, CortexPrism can run reflection asynchronously. Reflection performs LLM self-assessment and extracts useful behavior patterns, confidence signals, and learned strategies.

Important files:

- `src/agent/reflect.ts`: per-turn reflection and consolidation.
- `src/memory/store.ts`: memory persistence and retrieval.
- `src/memory/embeddings.ts`: embedding provider implementations.
- `src/memory/skills.ts`: skill loading and context injection.

## Memory Commands

```bash
cortex memory search "database migrations"
cortex memory search "database migrations" --semantic
cortex memory add "CortexPrism uses Deno 2.x"
cortex reflect list
cortex reflect consolidate
```

## Operational Notes

- Memory writes and reflection are fire-and-forget tasks and should not block user responses.
- The scheduler daemon can run periodic memory consolidation.
- Memory state lives under the configured data directory, normally `~/.cortex/data/memory.db`.
- If semantic search quality is poor, verify the configured embedder and stored embeddings.
