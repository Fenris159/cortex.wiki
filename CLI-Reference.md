# CLI Reference

All commands are invoked through the `cortex` binary. In a source checkout, Deno tasks run the same entrypoint from `src/main.ts`.

## Global Form

```bash
cortex <command> [options]
```

Common global options:

| Option | Environment Variable | Purpose |
|---|---|---|
| `--config`, `-c` | `CORTEX_CONFIG` | Path to config file. |
| `--data-dir` | `CORTEX_DATA_DIR` | Data directory path. |
| `--verbose`, `-v` | None | Enable verbose logging. |
| `--help`, `-h` | None | Show help. |
| `--version`, `-V` | None | Show version. |

## Development Tasks

From the repository root:

```bash
deno task dev            # Run src/main.ts with --allow-all
deno task chat           # Run cortex chat
deno task serve          # Run cortex serve
deno task migrate        # Run DB migrations
deno task check          # Type-check src/main.ts
deno task lint           # Run deno lint
deno task fmt            # Format code
deno task test           # Run tests with --allow-all
deno task daemon         # Run daemon supervisor in foreground
deno task daemon:start   # Start daemon supervisor in background
```

Formatting is configured for 100-character lines, 2-space indentation, single quotes, and semicolons.

## Core Commands

| Command | Purpose |
|---|---|
| `cortex chat` | Interactive streaming chat session. |
| `cortex setup` | Re-run first-run setup wizard. |
| `cortex sessions` | List recent chat sessions. |
| `cortex serve` | Start HTTP server, WebSocket API, and Web UI. |
| `cortex daemon` | Manage validator, executor, and scheduler daemons. |
| `cortex stop` | Stop server, daemons, or both. |
| `cortex run <file>` | Execute a code file in the sandbox or subprocess mode. |
| `cortex memory` | Search and manage memory. |
| `cortex reflect` | Inspect and consolidate reflection patterns. |
| `cortex vault` | Store, retrieve, list, and delete encrypted credentials. |
| `cortex policy` | Manage allow and deny policy rules. |
| `cortex jobs` | Manage scheduled cron jobs. |
| `cortex migrate` | Initialize or migrate all databases. |

## Chat

```bash
cortex chat
cortex chat --model gpt-4o
cortex chat --resume sess_abc123
cortex chat -s sess_abc123
cortex chat --no-stream
```

Slash commands:

```text
/exit   Quit
/help   Show available commands
/clear  Clear the screen
```

## Server

```bash
cortex serve
cortex serve --port 8080 --host 0.0.0.0
cortex serve -d
cortex serve -d -r
cortex serve -s
cortex stop
cortex stop --server-only
cortex stop --daemon-only
```

Default foreground server: `http://127.0.0.1:3000`.

## Daemons

```bash
cortex daemon start
cortex daemon stop
cortex daemon restart
cortex daemon run
cortex daemon status
```

The daemon supervisor manages:

- Validator: approves or rejects tool intents.
- Executor: executes approved tool calls.
- Scheduler: runs cron jobs and memory consolidation.

## Code Runner

```bash
cortex run script.py
cortex run script.py --no-sandbox
cortex run script.py --fix
cortex run script.py --fix --max-fix 6
```

Supported languages: `python`, `javascript`, `typescript`, `bash`, `ruby`, `go`, and `rust`.

## Memory and Reflection

```bash
cortex memory search "project facts"
cortex memory search "project facts" --semantic
cortex memory add "The project is called CortexPrism"
cortex reflect list
cortex reflect consolidate
```

## Vault and Policy

```bash
cortex vault store github_token
cortex vault get github_token
cortex vault list
cortex vault delete github_token

cortex policy list
cortex policy add shell "rm\\s+-rf\\s+/" deny "Block root delete"
cortex policy remove <id>
cortex policy check shell "ls -la"
```

Set `CORTEX_VAULT_KEY` before using vault commands.

## Git and GitHub

```bash
cortex git status [--agent <id>]
cortex git log [--agent <id>] [--limit 20]
cortex git diff [--agent <id>] [--stat] [--file <path>]
cortex git add <file...> [--agent <id>]
cortex git add --all [--agent <id>]
cortex git commit <message> [--agent <id>]
cortex git push [--agent <id>] [--remote origin] [--branch <name>]
cortex git pull [--agent <id>] [--remote origin] [--branch <name>]
cortex git clone <url> <dest> [--branch <name>]
cortex git branch [--agent <id>]
cortex git branch --create <name> [--agent <id>]
cortex git branch --checkout <name> [--agent <id>]
cortex git remote [--agent <id>]
```

```bash
cortex github token
cortex github pr list <repo> [--state open] [--limit 10]
cortex github pr get <repo> <number>
cortex github pr create <repo> <title> <head> <base> [--body "..."] [--draft]
cortex github pr merge <repo> <number> [--method merge|squash|rebase]
cortex github issue list <repo> [--state open] [--limit 10]
cortex github issue create <repo> <title> [--body "..."] [--labels a,b]
cortex github repo list [--type all|owner|public|private] [--limit 20]
```

GitHub authentication is resolved from `GITHUB_TOKEN`, config `githubToken`, or vault entry `github_token`.

## Plugin and Marketplace Commands

```bash
cortex plugins install ./my-plugin/manifest.json
cortex plugins install https://example.com/my-plugin/manifest.json
cortex plugins list
cortex plugins enable my-plugin
cortex plugins disable my-plugin
cortex plugins update my-plugin
cortex plugins update --all
cortex plugins verify my-plugin
cortex plugins permissions my-plugin
cortex plugins remove my-plugin

cortex marketplace list
cortex marketplace install plugins/slack-bot
cortex marketplace categories
cortex marketplace stats
```

See [[Plugin System|Plugin-System]] and [[Plugin Development|Plugin-Development]].

## Advanced Commands

The repository also includes command modules for update management, nodes, remote agents, MCP server mode, pipeline hooks, triggers, workflows, projects, channels, evaluations, services, desktop automation, and agent import. Use `cortex <command> --help` for exact arguments.
