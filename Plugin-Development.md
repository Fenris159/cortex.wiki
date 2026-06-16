# Plugin Development

This guide summarizes how to build CortexPrism plugins from the repository plugin documentation.

## Recommended Plugin Structure

```text
my-plugin/
├── manifest.json
├── README.md
├── LICENSE
├── src/
│   └── index.ts
├── tests/
├── CHANGELOG.md
└── AI.md
```

`AI.md` is required when AI tools assisted with the plugin and the marketplace submission declares AI assistance.

## Manifest Required Fields

| Field | Purpose |
|---|---|
| `name` | Kebab-case plugin name and primary key. |
| `version` | SemVer version. |
| `description` | User-facing summary. |
| `kind` | `esm`, `mcp`, or `wasm`. |
| `entryPoint` | Module, server, or WASM entrypoint. |
| `runtime` | Runtime requirements. |
| `capabilities` | Extension points and permissions requested by the plugin. |

## ESM Module Exports

ESM plugins can export:

- `tools: Tool[]`
- `providers: Record<string, ProviderFactory>`
- `onInstall`
- `onLoad`
- `onActivate`
- `onDeactivate`
- `onUnload`
- `onUninstall`
- `onConfigChange`
- `preMiddleware`
- `postMiddleware`

## PluginContext

Plugin code receives a context object with:

| API | Purpose |
|---|---|
| `ctx.state` | Persistent plugin state with `get`, `set`, `delete`, and `list`. |
| `ctx.config` | Typed access to `plugins.<name>` config values. |
| `ctx.logger` | Prefixed `info`, `warn`, `error`, and `debug` logging. |
| `ctx.host` | Host API for runtime registration, including tools. |
| `ctx.pluginId` | Plugin identifier. |
| `ctx.pluginDir` | Plugin data directory. |

## Event Bus

Plugins can react to:

- `session:start`
- `session:end`
- `tool:pre-execute`
- `tool:post-execute`
- `llm:pre-call`
- `llm:post-call`
- `agent:turn-start`
- `agent:turn-end`
- `config:change`
- `daemon:status`

## Settings UI

Declare settings in `manifest.json` under `ui.settings`. Supported field types include:

- `text`
- `number`
- `boolean`
- `select`
- `secret`

The Web UI renders these fields and stores values under `plugins.<plugin-name>` in the main config file.

## Development Workflow

```bash
cortex plugins install ./my-plugin/manifest.json
cortex plugins enable my-plugin
cortex plugins list
cortex plugins permissions my-plugin
cortex plugins verify my-plugin
cortex plugins disable my-plugin
```

For marketplace plugins:

```bash
cortex marketplace install plugins/<slug>
```

## Best Practices

- Keep each plugin focused on one responsibility.
- Declare the smallest permission set possible.
- Validate all tool inputs.
- Use explicit timeouts for network calls and subprocesses.
- Return structured, actionable errors.
- Avoid storing secrets in plugin state; use config secret fields or the vault.
- Make lifecycle hooks idempotent.
- Clean up timers, subscriptions, and processes in unload/deactivate hooks.
- Test plugin loading, enabling, tool execution, settings, and uninstall behavior.

## Anti-Patterns

- Requesting broad filesystem or shell permissions for convenience.
- Running long-lived background work without cancellation.
- Swallowing errors without logs.
- Mutating global state outside lifecycle hooks.
- Bundling secrets or environment-specific paths.
- Publishing breaking changes without SemVer major version bumps.

## Source Documentation

Detailed plugin docs are maintained in:

- `docs/plugins/README.md`
- `docs/plugins/getting-started.md`
- `docs/plugins/developing.md`
- `docs/plugins/manifest-reference.md`
- `docs/plugins/best-practices.md`
- `docs/plugins/publishing.md`
- `docs/plugins/submission-standards.md`
