# Execution Control Protocol (ECP)

**ECP (Execution Control Protocol)** is an open standard for defining, packaging, versioning, and deploying **execution environments for AI agents**: portable specifications that describe what an agent can see, which tools it can use, and how it runs.

ECP builds on the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). MCP standardizes how models call tools; ECP standardizes how agents, tools, context, and policies execute together.

## Website and documentation

Browse guides, reference, and comparisons at **[executioncontrolprotocol.io](https://executioncontrolprotocol.io)**.

## Core repositories

| Repository | What it is |
| ---------- | ---------- |
| [**executioncontrolprotocol**](https://github.com/executioncontrolprotocol/executioncontrolprotocol) | Main monorepo: TypeScript types, JSON Schema, runtime engine, CLI (`ecp`), examples, and the canonical Context spec |
| [**docs**](https://github.com/executioncontrolprotocol/docs) | Public documentation site (Mintlify) published at [executioncontrolprotocol.io](https://executioncontrolprotocol.io) |

## npm packages

Packages are published under the [`@executioncontrolprotocol` scope](https://www.npmjs.com/search?q=scope%3Aexecutioncontrolprotocol):

| Package | Description |
| ------- | ----------- |
| [`@executioncontrolprotocol/cli`](https://www.npmjs.com/package/@executioncontrolprotocol/cli) | Command-line tool: `ecp run`, `ecp validate`, `ecp trace`, … |
| [`@executioncontrolprotocol/runtime`](https://www.npmjs.com/package/@executioncontrolprotocol/runtime) | Runtime engine that loads, validates, and executes Context manifests |
| [`@executioncontrolprotocol/spec`](https://www.npmjs.com/package/@executioncontrolprotocol/spec) | Specification types, generated JSON Schema, and validation helpers |
| [`@executioncontrolprotocol/plugins`](https://www.npmjs.com/package/@executioncontrolprotocol/plugins) | Plugin contracts and manifest types for providers, executors, loggers, and memory |

**Install the CLI globally:**

```bash
npm install -g @executioncontrolprotocol/cli
```

For source, issues, and contributions, use the [main repository](https://github.com/executioncontrolprotocol/executioncontrolprotocol).
