# Getting Started

This page gets a new user from a clean machine to a working CortexPrism chat session.

## Requirements

- Deno v2.0 or later.
- Linux, macOS, or Windows through WSL2.
- 4 GB RAM minimum; 8 GB or more recommended.
- 500 MB storage for the base install, plus additional space for databases, session history, plugin data, and workspaces.
- An API key for at least one supported LLM provider, unless using local Ollama.
- Docker is optional but recommended for isolated code execution.

## Install Deno

```bash
curl -fsSL https://deno.land/install.sh | sh
```

Package manager alternatives:

```bash
# macOS
brew install deno

# Windows
scoop install deno
winget install DenoLand.Deno
```

## Clone the Repository

```bash
git clone https://github.com/CortexPrism/cortex.git
cd cortex
```

For a source checkout, the current repository exposes Deno tasks in `deno.json`. The quickest first run is:

```bash
deno task chat
```

This runs `src/main.ts chat`, initializes databases as needed, and starts the setup flow if no config exists.

Useful setup and validation tasks:

```bash
deno task migrate   # Initialize or migrate SQLite databases
deno task check     # Type-check src/main.ts
deno task lint      # Run deno lint
deno task test      # Run tests with --allow-all
```

## First-Run Setup Wizard

Run the setup wizard explicitly with:

```bash
cortex setup
```

The wizard prompts for:

1. LLM provider: Anthropic, OpenAI, Google, Mistral, Groq, DeepSeek, OpenRouter, xAI, Together AI, AWS Bedrock, Cohere, or Ollama.
2. API key or local endpoint details.
3. Default model.
4. Data directory, normally `~/.cortex/data/`.

The config file is saved to `~/.cortex/config.json` unless overridden by `--config` or `CORTEX_CONFIG`.

## Start Chatting

```bash
cortex chat
```

On chat startup CortexPrism:

1. Starts the validator, executor, and scheduler daemons when needed.
2. Creates or resumes a chat session.
3. Retrieves relevant memory and injects it into context.
4. Connects to the configured LLM provider.
5. Streams model output back to the terminal.
6. Validates every tool request before execution.
7. Stores session messages, memory summaries, and Lens audit events.

Try these prompts:

- `What can you do?`
- `Search the web for latest AI news`
- `Run a Python script that calculates fibonacci`
- `Remember that my project is called Project X`
- `Read the file ~/.cortex/config.json`

Chat slash commands:

```text
/help   Show chat commands
/clear  Clear the screen
/exit   Quit
```

## Run the Web UI

```bash
cortex serve
```

Default address: `http://127.0.0.1:3000`.

Use a custom host or port:

```bash
cortex serve --host 0.0.0.0 --port 8080
```

Background server controls:

```bash
cortex serve -d      # Start in background
cortex serve -d -r   # Restart background server
cortex serve -s      # Stop background server
cortex stop          # Stop server and daemons
```

## Docker Usage

The public documentation describes a container image for containerized deployments:

```bash
docker pull cortexprism/cortex:latest

docker run -it --rm \
  -v ~/.cortex:/home/cortex/.cortex \
  -e CORTEX_VAULT_KEY=your-passphrase \
  cortexprism/cortex:latest chat

docker run -d --rm \
  -p 3000:3000 \
  -v ~/.cortex:/home/cortex/.cortex \
  cortexprism/cortex:latest serve
```

Use `CORTEX_VAULT_KEY` when the container needs vault access.

## Next Steps

- Configure additional providers in [[Configuration|Configuration]].
- Learn day-to-day commands in [[CLI Reference|CLI-Reference]].
- Understand the runtime in [[Architecture Overview|Architecture-Overview]].
- Build extensions with [[Plugin Development|Plugin-Development]].
