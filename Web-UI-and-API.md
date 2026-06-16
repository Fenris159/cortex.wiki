# Web UI and API

CortexPrism includes an HTTP server, WebSocket streaming endpoint, and web UI.

## Starting the Server

```bash
cortex serve
cortex serve --port 8080 --host 0.0.0.0
cortex serve -d
cortex serve -d -r
cortex serve -s
```

Default address: `http://127.0.0.1:3000`.

## Web UI Areas

The Web UI provides tabs for:

- Chat with WebSocket streaming.
- Editor with CodeMirror-based file editing.
- Git status, diff, commit, push, and pull.
- GitHub pull requests, issues, and repository details.
- Code Runner for sandboxed execution and live output.
- Cortex Lens activity timeline.
- Memory search and inspection.
- Jobs dashboard.
- Sessions and sub-agent session views.
- Agents and services.
- Settings and agent soul/persona editing.
- Plugins and marketplace browsing.
- Analytics and logs.
- Distributed nodes where enabled.

## REST API Examples

Common routes from the repository documentation include:

```text
GET    /api/health
GET    /api/sessions?limit=20
GET    /api/sessions/:id
GET    /api/sessions/:id/events
GET    /api/sessions/:id/messages
POST   /api/sessions/:id/resume
DELETE /api/sessions/:id
GET    /api/jobs?status=pending
GET    /api/memory/search?q=<query>
GET    /api/workspace/git/status
GET    /api/sessions/:id/children
```

Plugin management APIs include:

```text
GET    /api/plugins
POST   /api/plugins
GET    /api/plugins/:name
POST   /api/plugins/:name
DELETE /api/plugins/:name
GET    /api/plugins/:name/config
PUT    /api/plugins/:name/config
GET    /api/plugins/:name/settings
GET    /api/plugins/:name/panel
GET    /api/plugins/:name/panel.js
GET    /api/plugins/panels
```

Use source route files in `src/server/router.ts` as the authoritative API list when adding new endpoints.

## WebSocket Sessions

The WebSocket layer streams chat output and tool progress to the browser. It uses the same agent loop and tool registry as CLI chat, so tool validation, memory, Lens logging, and reflection behavior remain consistent.

Primary files:

- `src/server/server.ts`
- `src/server/router.ts`
- `src/server/ws.ts`
- `src/server/ui.ts`
- `src/server/auth.ts`

## Authentication

Server auth code uses PBKDF2-backed session management. When exposing the server beyond localhost, place it behind TLS and a trusted reverse proxy or use the built-in auth configuration appropriate for the deployment.

## GitHub Integration

The Web UI and CLI can use GitHub features when authentication is configured through:

1. `GITHUB_TOKEN` environment variable.
2. `githubToken` in config.
3. Vault entry `github_token`.

GitHub functionality includes PRs, issues, repo browsing, branch data, and agent tool access.
