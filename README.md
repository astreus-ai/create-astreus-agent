![Astreus](assets/intro.webp)

CLI tool to scaffold new Astreus AI agent projects with best practices and sensible defaults.

[![npm version](https://badge.fury.io/js/@astreus-ai%2Fcreate-astreus-agent.svg)](https://badge.fury.io/js/@astreus-ai%2Fcreate-astreus-agent)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D22.0.0-brightgreen)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Usage

```bash
# Using npx (recommended)
npx @astreus-ai/create-astreus-agent my-agent

# Using npm
npm create @astreus-ai/astreus-agent my-agent

# Using pnpm
pnpm create @astreus-ai/astreus-agent my-agent
```

## What's Included

The generated project includes:

```
my-agent/
├── src/
│   └── index.ts      # Agent setup and entry point (index.js with --js)
├── package.json
├── tsconfig.json     # TypeScript only
├── .env.example
├── .gitignore
└── README.md
```

## Options

Run it without flags to answer each question interactively. Any flag you pass skips that question; `--yes` uses the defaults for the rest.

```bash
# Anthropic agent with memory and knowledge, no questions asked
npx @astreus-ai/create-astreus-agent my-agent --provider anthropic --memory --knowledge --yes

# JavaScript project with sub-agents and MCP
npx @astreus-ai/create-astreus-agent my-agent --js --subagents --mcp
```

| Flag | Description |
|------|-------------|
| `--provider <name>` | `openai`, `anthropic`, `google`, `ollama` or `multiple` |
| `--memory` | Persistent agent memory |
| `--knowledge` | Knowledge base (RAG) |
| `--graph` | Graph workflows |
| `--subagents` | Sub-agents |
| `--plugins` | A custom plugin |
| `--mcp` | MCP integration |
| `--js` | Generate JavaScript instead of TypeScript |
| `-y`, `--yes` | Use defaults for anything not given (name `my-astreus-agent`, OpenAI, TypeScript, no features) |
| `-h`, `--help` | Show help |

## Getting Started

After creating your project:

```bash
cd my-agent
npm install
cp .env.example .env
# Add your API keys to .env
npm run dev
```

## Related Packages

- [@astreus-ai/astreus](https://github.com/astreus-ai/astreus) - Core AI agent framework
- [@astreus-ai/astreus-cli](https://github.com/astreus-ai/astreus-cli) - Interactive terminal interface

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

Astreus Team - [https://astreus.org](https://astreus.org)

Project Link: [https://github.com/astreus-ai/create-astreus-agent](https://github.com/astreus-ai/create-astreus-agent)
