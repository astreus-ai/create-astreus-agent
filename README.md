![Astreus AI](assets/intro.webp)

# create-astreus-agent

Scaffold a new [Astreus AI](https://github.com/astreus-ai/astreus) agent project in one command. It generates a small TypeScript or JavaScript project with a working chat loop, the provider of your choice and the framework features you pick.

[![npm version](https://img.shields.io/npm/v/@astreus-ai/create-astreus-agent)](https://www.npmjs.com/package/@astreus-ai/create-astreus-agent)
[![npm downloads](https://img.shields.io/npm/dm/@astreus-ai/create-astreus-agent)](https://www.npmjs.com/package/@astreus-ai/create-astreus-agent)
[![Node.js version](https://img.shields.io/node/v/@astreus-ai/create-astreus-agent)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/github/license/astreus-ai/create-astreus-agent)](LICENSE)
[![GitHub Discussions](https://img.shields.io/badge/discussions-GitHub-blue?logo=github)](https://github.com/astreus-ai/create-astreus-agent/discussions)

## Requirements

- Node.js 22 or newer.
- An API key for OpenAI, Anthropic or Gemini, or a running [Ollama](https://ollama.com) server, to run the generated agent.

## Quick start

```bash
npx @astreus-ai/create-astreus-agent my-agent
cd my-agent
npm install
cp .env.example .env   # then add your API key
npm run dev
```

The same scaffolder runs through the `create` commands of npm and pnpm:

```bash
npm create @astreus-ai/astreus-agent my-agent
pnpm create @astreus-ai/astreus-agent my-agent
```

The generated agent starts an interactive chat in the terminal. Type a message to talk to it, or `exit` to quit.

## Options

Run it without flags to answer each question interactively. Any flag you pass skips that question; `--yes` uses the defaults for the rest.

```bash
# Anthropic agent with memory and knowledge, no questions asked
npx @astreus-ai/create-astreus-agent my-agent --provider anthropic --memory --knowledge --yes

# JavaScript project with sub-agents and a custom plugin
npx @astreus-ai/create-astreus-agent my-agent --js --subagents --plugins
```

| Flag | Description |
|------|-------------|
| `--provider <name>` | `openai`, `anthropic`, `google`, `ollama` or `multiple` |
| `--memory` | Turn on persistent agent memory |
| `--knowledge` | Turn on the knowledge base (RAG) and add a commented example for loading a document |
| `--graph` | Add a commented graph workflow example |
| `--subagents` | Add a commented sub-agent example |
| `--plugins` | Add a commented custom plugin example |
| `--mcp` | Listed in the generated README only; no MCP code is generated yet |
| `--js` | Generate JavaScript instead of TypeScript |
| `-y`, `--yes` | Use defaults for anything not given (name `my-astreus-agent`, OpenAI, TypeScript, no features) |
| `-h`, `--help` | Show help |

Project names may contain letters, numbers, dashes and underscores. The scaffolder stops if the target directory already exists.

## What gets generated

```
my-agent/
├── src/
│   └── index.ts      # Agent setup and chat loop (index.js with --js)
├── package.json
├── tsconfig.json     # TypeScript only
├── .env.example
├── .gitignore
└── README.md
```

The project depends on [`@astreus-ai/astreus`](https://www.npmjs.com/package/@astreus-ai/astreus) `^0.6.3` and `dotenv`, which loads `.env` at startup.

| Script | TypeScript | JavaScript |
|--------|------------|------------|
| `npm run dev` | Runs `src/index.ts` with `tsx` | Runs `src/index.js` |
| `npm run build` | Compiles to `dist/` with `tsc` | Not generated |
| `npm start` | Runs `dist/index.js` | Runs `src/index.js` |

Each provider starts with this model and environment variable:

| `--provider` | Model | `.env.example` |
|--------------|-------|----------------|
| `openai` (default) | `gpt-4o` | `OPENAI_API_KEY` |
| `anthropic` | `claude-sonnet-5` | `ANTHROPIC_API_KEY` |
| `google` | `gemini-2.0-flash` | `GEMINI_API_KEY` |
| `ollama` | `llama3` | `OLLAMA_BASE_URL` (no key needed) |
| `multiple` | `gpt-4o` | `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` |

The agent stores its data in a local SQLite file (`astreus.db`) by default; set `DB_URL` to use PostgreSQL instead. Ollama projects connect to `http://localhost:11434` unless `OLLAMA_BASE_URL` is set. With `--knowledge`, `.env.example` also includes `KNOWLEDGE_DB_URL`; point it at a PostgreSQL database with the pgvector extension. The framework's [`.env.example`](https://github.com/astreus-ai/astreus/blob/main/.env.example) lists every supported variable.

## Development

```bash
npm install
npm run build          # build dist/ with tsup
node dist/index.js my-agent --yes   # try the local build
npm run dev            # rebuild on change
npm run format:check   # Prettier check (npm run format fixes it)
npm run lint           # ESLint
```

## Related projects

| Project | Description |
|---------|-------------|
| [astreus](https://github.com/astreus-ai/astreus) | The framework, published as [`@astreus-ai/astreus`](https://www.npmjs.com/package/@astreus-ai/astreus) |
| [astreus-cli](https://github.com/astreus-ai/astreus-cli) | Interactive terminal chat, published as [`@astreus-ai/astreus-cli`](https://www.npmjs.com/package/@astreus-ai/astreus-cli) |
| [examples](https://github.com/astreus-ai/examples) | Runnable example projects |

Documentation: [astreus.pzza.works/docs](https://astreus.pzza.works/docs)

## Community

- Questions and ideas: [GitHub Discussions](https://github.com/astreus-ai/create-astreus-agent/discussions)
- Bug reports and feature requests: [GitHub Issues](https://github.com/astreus-ai/create-astreus-agent/issues)

## Security

Please do not report security vulnerabilities in public issues. Report them privately through [GitHub private vulnerability reporting](https://github.com/astreus-ai/create-astreus-agent/security/advisories/new).

## Contributing

Contributions are welcome.

1. Fork the repository and create a branch from `main`.
2. Make your change.
3. Run `npm run format:check`, `npm run lint` and `npm run build`.
4. Open a pull request that explains what changed and why.

## License

[MIT](LICENSE)
