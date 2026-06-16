# Operations and Security

CortexPrism is designed to let agents use powerful tools while keeping operations observable and policy-gated.

## Parallax Security Model

Every tool call passes through a three-stage validation gate before execution:

```text
Agent emits tool call
  -> checkPolicy('tool', toolName)
  -> checkPolicy('shell', command) for shell/code execution
  -> checkPolicy('domain', hostname) for web/network actions
  -> DENY: return error to agent, no execution
  -> ALLOW: execute tool and log result
```

Policy checks are logged to Cortex Lens.

## Policy Engine

Rules are matched by kind and priority:

```text
for rule in rules where kind matches, ordered by priority ascending:
  if regex(rule.pattern).test(value):
    return allow or deny with reason
return default allow
```

Lower priority number means higher precedence.

Default deny rules block known dangerous commands such as recursive root deletes, fork bombs, direct disk writes, and world-writable root permissions.

## Managing Policies

```bash
cortex policy list
cortex policy add shell "rm\\s+-rf\\s+/" deny "Block root delete"
cortex policy check shell "ls -la"
cortex policy remove <id>
```

Add explicit deny rules for sensitive paths, deployment commands, network domains, or destructive operations specific to your environment.

## Credential Vault

The vault stores credentials encrypted with AES-256-GCM. The key is derived from `CORTEX_VAULT_KEY` using PBKDF2 with SHA-256 and 100,000 iterations.

```bash
export CORTEX_VAULT_KEY='a-long-local-passphrase'
cortex vault store github_token
cortex vault get github_token
cortex vault list
cortex vault delete github_token
```

Vault properties:

- The passphrase is never stored by CortexPrism.
- Encrypted entries live in `vault.db`.
- Access is logged in `vault_access_log`.
- Losing `CORTEX_VAULT_KEY` means losing access to encrypted vault entries.

## Sandboxed Code Execution

`cortex run` and the code execution tool can run code in ephemeral Docker containers or direct subprocess fallback.

```bash
cortex run script.py
cortex run script.py --no-sandbox
cortex run script.py --fix --max-fix 6
```

Supported languages: `python`, `javascript`, `typescript`, `bash`, `ruby`, `go`, and `rust`.

Operational recommendations:

- Install Docker for stronger isolation.
- Use policy rules to deny risky shell patterns.
- Avoid `--no-sandbox` for untrusted code.
- Review Lens events after high-risk tool use.

## Cortex Lens Audit Trail

Cortex Lens records security-relevant and operational events:

- Session creation, resume, and close events.
- LLM calls with provider, model, token usage, cost, and timing where available.
- Tool calls, arguments, success/failure, and duration.
- Policy checks with allow/deny result and reason.
- Vault access events.
- Job and daemon events.

Lens data is stored in `lens.db`.

## Daemon Operations

The supervisor manages validator, executor, and scheduler processes. It uses exponential backoff for restarts and handles graceful shutdown on `SIGINT` and `SIGTERM`.

```bash
cortex daemon status
cortex daemon start
cortex daemon restart
cortex daemon stop
cortex daemon run
```

Daemon IPC sockets live under `/tmp/cortex/`:

- `/tmp/cortex/validator.sock`
- `/tmp/cortex/executor.sock`
- `/tmp/cortex/scheduler.sock`

The validator is fail-closed: if validation cannot be completed, the tool call should be denied.

## Production Checklist

- Set `CORTEX_VAULT_KEY` through a secret manager or protected service environment.
- Use Docker or stronger sandboxing for code execution.
- Add local policy rules for destructive commands and sensitive network domains.
- Run the server behind TLS and authentication when exposed beyond localhost.
- Back up databases and workspaces.
- Monitor logs, Lens events, and Prometheus metrics where enabled.
