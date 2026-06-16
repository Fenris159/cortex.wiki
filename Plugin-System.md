# Plugin System

Plugins extend CortexPrism with tools, UI panels, CLI commands, LLM providers, config extensions, middleware, event listeners, memory backends, and embedding providers.

## Plugin Types

| Kind | Technology | Best For |
|---|---|---|
| `esm` | JavaScript/TypeScript modules loaded with dynamic `import()`. | Most plugins: tools, UI, providers, middleware. |
| `mcp` | Model Context Protocol JSON-RPC servers. | Wrapping existing MCP tool servers. |
| `wasm` | WebAssembly modules. | Performance-critical or multi-language plugins. |

## Lifecycle

```text
DISCOVERED -> INSTALLED -> LOADING -> ACTIVE
                                      |
                                      v
                                  UNLOADING -> REMOVED
```

Lifecycle hooks:

| Hook | Trigger |
|---|---|
| `onInstall` | Manifest stored and plugin files staged. |
| `onLoad` | Module imported into memory. |
| `onActivate` | Tools, providers, commands, listeners, and panels registered. |
| `onDeactivate` | Plugin begins disabling. |
| `onUnload` | Module unloaded. |
| `onUninstall` | Registry entry and files removed. |
| `onConfigChange` | Plugin config changes. |

## Architecture

```text
PluginManager
  -> install / enable / disable / remove
  -> Loader: esm / mcp / wasm
  -> Plugin Module
    -> tools[] -> ToolRegistry
    -> providers{} -> provider registry
    -> lifecycle hooks
    -> middleware
    -> event listeners
    -> UI panels
```

Plugins integrate with:

- Agent loop through registered tools.
- Server through REST APIs and UI panels.
- CLI through `@cliffy/command` command registration.
- Event bus through lifecycle events.
- Config through `~/.cortex/config.json` under `plugins.<name>`.
- Marketplace through published manifests.

## Capabilities and Permissions

Common extension capabilities:

- `tools`
- `cli:commands`
- `ui:panel`
- `ui:widget`
- `config:schema`
- `config:provider`
- `memory:store`
- `memory:embedder`
- `events:listener`
- `middleware:pre`
- `middleware:post`

Common permissions:

- `fs:read`, `fs:write`, `fs:list`, `fs:edit`, `fs:delete`, `fs:search`
- `shell:run`
- `network:fetch`, `net:outbound`, `net:inbound`
- `db:read`, `db:write`

## Trust Levels

| Level | Sandbox | Notes |
|---|---|---|
| `untrusted` | Worker sandbox. | Limited to declared permissions. |
| `signed` | Worker sandbox. | Broader permissions based on signature. |
| `trusted` | In-process. | Full declared permissions. |

Use the least privileged trust level and capability set that works.

## Plugin Storage

```text
~/.cortex/data/plugins/
├── <plugin-name>/
│   ├── esm/
│   ├── wasm/
│   ├── data/
│   └── state.json
```

Settings are stored in `~/.cortex/config.json` under `plugins.<name>`. The Web UI can render settings from manifest `ui.settings` fields.

## CLI Management

```bash
cortex marketplace install plugins/slack-bot
cortex plugins install https://example.com/my-plugin/manifest.json
cortex plugins install ./my-plugin/manifest.json
cortex plugins list
cortex plugins enable my-plugin
cortex plugins disable my-plugin
cortex plugins update my-plugin
cortex plugins update --all
cortex plugins verify my-plugin
cortex plugins permissions my-plugin
cortex plugins remove my-plugin
```

## Plugin APIs

Plugin REST APIs include list, install, enable/disable, delete, config, settings, and panel endpoints. See [[Web UI and API|Web-UI-and-API]].

Developer details are in [[Plugin Development|Plugin-Development]]. Publishing details are in [[Marketplace Publishing|Marketplace-Publishing]].
