# Contributing

Contributions are welcome. This page summarizes the repository's contribution workflow and the conventions expected by CI.

## Development Setup

```bash
git clone https://github.com/CortexPrism/cortex.git
cd cortex
deno task check
deno task lint
deno task fmt
deno task test
```

Create a branch for your work:

```bash
git checkout -b feat/my-feature
```

## Pull Request Workflow

1. Create a focused feature or fix branch.
2. Make the smallest maintainable change that solves the problem.
3. Run `deno task check`.
4. Run `deno task lint`.
5. Run `deno task fmt` or `deno fmt --check` as appropriate.
6. Run relevant tests with `deno task test` or a targeted `deno test` command.
7. Update docs and `CHANGELOG.md` when user-facing behavior changes.
8. Open a PR against `main`.

## Code Conventions

- TypeScript strict mode.
- No implicit `any` unless explicitly justified by existing lint configuration.
- Avoid non-null assertions without justification.
- No hardcoded secrets.
- Use `CORTEX_VAULT_KEY`, vault entries, or environment variables for sensitive data.
- No hardcoded application paths; use path helpers from `src/config/paths.ts`.
- Prefer `async`/`await` over raw promise chains.
- Fire-and-forget tasks must use `.catch(() => {})` or equivalent boundary handling so they do not block the user response.
- Catch errors at boundaries and surface useful messages.

Formatting from `deno.json`:

- 100-character line width.
- 2-space indentation.
- Single quotes.
- Semicolons.

## Commit Style

Use conventional commits:

```text
feat: add discord channel adapter
fix: handle empty response from Ollama
docs: update CLI reference for vault command
chore: bump deno.json dependencies
```

## Adding a New Tool

1. Create `src/tools/builtin/your_tool.ts` implementing the `Tool` interface.
2. Register it in `src/cli/chat.ts`.
3. Add it to `src/server/ws.ts` if it should be available in WebSocket sessions.
4. Add policy rules if it executes shell commands, accesses the network, mutates files, or handles secrets.
5. Add tests or targeted verification.
6. Document the tool if it is user-facing.

## Adding a New CLI Command

1. Create `src/cli/your-cmd.ts` exporting a `Command` from `@cliffy/command`.
2. Register it in `src/main.ts`.
3. Document it in `README.md` or this wiki as appropriate.
4. Add a changelog entry for user-facing changes.
5. Add tests or smoke checks.

## Adding a Database Migration

1. Create `src/db/migrations/NNN_description.sql`.
2. Register it in `src/db/migrate.ts` in the migration targets array.
3. Make the migration idempotent.
4. Never edit a migration that may already have been applied.
5. Add tests or local migration verification.

## CI Expectations

The GitHub workflow checks:

- `VERSION` matches `deno.json` `version`.
- `deno lint` passes.
- `deno fmt --check` passes.
- `deno check src/main.ts` passes.
- `deno test --allow-all` passes.

## Release Workflow

The release workflow runs on `v*` tags and verifies tag, `VERSION`, and `deno.json` consistency. It cross-compiles binaries with `deno compile`, packages platform artifacts, creates SHA-256 checksums, optionally signs artifacts with GPG, and publishes a GitHub Release.

Current release targets include Linux x64, Linux ARM64, macOS x64, macOS ARM64, and Windows x64.

## License

By contributing, you agree your contributions are licensed under the MIT License.
