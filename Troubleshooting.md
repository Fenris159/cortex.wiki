# Troubleshooting

This page lists common setup, runtime, and development issues.

## `deno task setup` Is Not Found

The public installation page mentions `deno task setup`, but the current repository `deno.json` exposes `chat`, `migrate`, `check`, `lint`, `fmt`, `test`, `serve`, and daemon tasks. For source checkout setup, use:

```bash
deno task migrate
deno task chat
```

Use `cortex setup` when running an installed `cortex` binary or a shell alias that points to `src/main.ts`.

## Provider Authentication Fails

Check:

- `~/.cortex/config.json` has the expected provider under `providers`.
- `defaultProvider` references an existing provider key.
- API key environment variables are exported in the same shell.
- Ollama is running if using `kind: "ollama"`.
- Bedrock config includes region in `baseUrl` and both key fields when required.

## Vault Cannot Decrypt Values

The vault key is derived from `CORTEX_VAULT_KEY`. If the value changes, existing entries cannot be decrypted.

```bash
export CORTEX_VAULT_KEY='the-original-passphrase'
cortex vault list
cortex vault get <name>
```

## Tool Calls Are Denied

Check policy rules:

```bash
cortex policy list
cortex policy check shell "your command"
```

Also check daemon status:

```bash
cortex daemon status
```

The validator is designed to fail closed when validation cannot be completed.

## Code Execution Is Not Isolated

Install Docker and verify it is available to the user running CortexPrism:

```bash
docker version
```

Avoid `--no-sandbox` for untrusted code.

## Web UI Is Unreachable

Check:

```bash
cortex serve --port 3000 --host 127.0.0.1
cortex daemon status
```

If binding for remote access, use:

```bash
cortex serve --host 0.0.0.0 --port 3000
```

Then verify firewall, reverse proxy, and authentication configuration.

## Database Problems

Run migrations:

```bash
deno task migrate
# or
cortex migrate
```

Verify `CORTEX_DATA_DIR` if CortexPrism appears to be using the wrong data directory.

## GitHub Integration Does Not Work

Provide a token through one of these methods:

1. `GITHUB_TOKEN` environment variable.
2. `githubToken` in config.
3. Vault entry named `github_token`.

Then check:

```bash
cortex github token
```

## CI Fails on Version Mismatch

The CI workflow requires `VERSION` and `deno.json` `version` to match exactly. Release tags must also match for release builds.

## Formatting or Type Checks Fail

Run:

```bash
deno task fmt
deno task lint
deno task check
deno task test
```

If a failure is unrelated to your change, document it in the PR, but do not ignore failures introduced by your branch.
