# Databases and Storage

CortexPrism stores runtime state in SQLite databases using WAL mode via `@libsql/client`. The default data directory is `~/.cortex/data/`.

## Data Paths

| Path | Purpose |
|---|---|
| `~/.cortex/config.json` | Main runtime configuration. |
| `~/.cortex/data/` | Runtime databases, plugin data, and workspaces. |
| `~/.cortex/data/plugins/<name>/` | Per-plugin code, data, and state. |
| `~/.cortex/data/workspaces/<agent-id>/` | Per-agent Git workspace. |
| `~/.cortex/install.json` | Install mode, version, and rollback state. |
| `~/.cortex/update-cache.json` | Update metadata cache. |
| `~/.cortex/update.lock` | Prevents concurrent updates. |

Override paths with `CORTEX_CONFIG` and `CORTEX_DATA_DIR`.

## Databases

| Database | Contents |
|---|---|
| `cortex.db` | Sessions, jobs, policy rules, workspace metadata, services, and core app state. |
| `memory.db` | Episodic, semantic, archival, and reflection memory, plus FTS/vector metadata. |
| `lens.db` | Cortex Lens audit events, tool calls, policy checks, LLM calls, and session events. |
| `vault.db` | Encrypted credential entries and vault access log. |
| `plugins.db` | Plugin registry, lifecycle state, capabilities, and marketplace metadata. |
| `sess_*.db` | Per-session message history. |

## Migrations

Migrations live in `src/db/migrations/` and are run through `src/db/migrate.ts`.

Development command:

```bash
deno task migrate
```

CLI command:

```bash
cortex migrate
```

Migration conventions:

- Create a new `NNN_description.sql` file for schema changes.
- Register the migration target in `src/db/migrate.ts`.
- Migrations must be idempotent.
- Never edit a migration that may have been applied; add a new migration instead.
- Checksums guard applied migrations.

## Session Storage

CortexPrism stores session metadata in the core database and message history in per-session databases. Sub-agent sessions record a `parent_session_id` so the UI and APIs can show parent-child relationships.

Relevant APIs and helpers include:

- `GET /api/sessions/:id/children`
- `getChildSessions(parentId)`
- `getParentSession(childId)`
- `countChildSessions(parentId)`

## Plugin Storage

```text
~/.cortex/data/plugins/
├── <plugin-name>/
│   ├── esm/
│   ├── wasm/
│   ├── data/
│   └── state.json
```

Plugin config lives in `~/.cortex/config.json` under `plugins.<plugin-name>`. Runtime state persists through `ctx.state` in each plugin's data directory.

## Workspace Storage

CortexPrism supports global and per-agent Git workspaces. Workspace code uses path traversal protections from `src/workspace/paths.ts` and Git operations from `src/workspace/git.ts`.

Use the CLI for workspace inspection:

```bash
cortex git status
cortex git diff --stat
cortex git status --agent <agent-id>
```

## Backup Guidance

For local backups, include:

- `~/.cortex/config.json`, excluding secrets if desired.
- `~/.cortex/data/*.db` and SQLite WAL/SHM sidecar files.
- `~/.cortex/data/plugins/` if plugins store local state.
- `~/.cortex/data/workspaces/` if agent workspaces contain unpushed changes.

Keep `CORTEX_VAULT_KEY` backed up separately. Vault data cannot be decrypted without it.
