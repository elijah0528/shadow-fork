# Shadow

> An open-source background coding agent that understands, reasons about, and contributes to existing codebases.

Shadow sets up isolated execution environments for AI agents to work on GitHub repositories, equipped with tools to understand code, edit files, run commands, and generate pull requests — all in real time.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Development Commands](#development-commands)
- [Execution Modes](#execution-modes)
- [Tool System](#tool-system)
- [Database Schema](#database-schema)
- [Project Structure](#project-structure)
- [Security](#security)
- [Contributing](#contributing)
- [Authors](#authors)
- [License](#license)

---

## Overview

Shadow is an AI coding platform that enables autonomous agents to work on GitHub repositories through real-time collaboration, semantic code search, and long-horizon task management. It provides hardware-isolated micro-VMs for safe, sandboxed code execution and a streaming chat interface for interacting with AI agents as they work.

### Key Capabilities

- **Agent Environment ("The Shadow Realm")** — GitHub repo integration, branch management, automatic workspace setup/cleanup on micro-VMs, and pull request generation with AI-authored commits.
- **Code Generation & Understanding** — Multi-provider LLM support, streaming chat, tool execution (file ops, terminal, search), a memory system for repository knowledge, semantic code search, and lightweight Shadow Wiki generation.
- **Real-time Collaboration** — WebSocket-powered streaming of chat messages, terminal output, task status, and todo updates.

---

## Architecture

Shadow is a Turborepo monorepo with three applications and four shared packages:

```
shadow-monorepo/
├── apps/
│   ├── frontend/          Next.js 15 + React 19 chat interface
│   ├── server/            Node.js orchestrator (LLM, WebSocket, tools)
│   └── sidecar/           Express service for isolated file/command execution
├── packages/
│   ├── db/                Prisma schema + PostgreSQL client
│   ├── types/             Shared TypeScript type definitions
│   ├── command-security/  Command validation & sanitization
│   ├── eslint-config/     Shared ESLint rules
│   └── typescript-config/ Shared tsconfig presets
├── scripts/               Deployment & database helper scripts
└── setup-script.sh        Interactive setup wizard
```

### Request Flow

1. User sends a message through the **frontend** chat UI.
2. The **server** receives it via Socket.IO, constructs a system prompt, and streams an LLM response.
3. When the LLM emits a tool call (e.g. `edit_file`, `run_terminal_cmd`), the server executes it — either locally or by forwarding to the **sidecar** running inside a Kata QEMU micro-VM.
4. Tool results stream back to the LLM; the final response streams back to the frontend.
5. On task completion the server commits changes, pushes a branch, and optionally opens a pull request.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15, React 19, Tailwind CSS, Radix UI, Monaco Editor, Socket.IO Client, TanStack Query |
| Backend | Node.js, Express, Socket.IO Server, AI SDK (Anthropic, OpenAI, OpenRouter, Groq, Ollama) |
| Sidecar | Express, Socket.IO Client, Winston |
| Database | PostgreSQL, Prisma ORM |
| Auth | BetterAuth (session-based), GitHub OAuth |
| Code Intelligence | Tree-sitter (multi-language), Pinecone (vector search) |
| Infrastructure | Docker, AWS EKS, Kata Containers (QEMU) |
| Monorepo | Turborepo, npm workspaces |

---

## Getting Started

### Prerequisites

- **Node.js** >= 22
- **npm** >= 10
- **PostgreSQL** (local instance or remote URL)

### Installation

```bash
# Clone the repo
git clone https://github.com/ishaan1013/shadow.git
cd shadow

# Install all dependencies
npm install

# Generate the Prisma client
npm run generate
```

### Quick Setup (Interactive)

The easiest path is the setup script — it prompts for your tokens and writes env files automatically:

```bash
./setup-script.sh
```

### Manual Setup

1. **Copy environment templates:**

```bash
cp apps/server/.env.template apps/server/.env
cp apps/frontend/.env.template apps/frontend/.env.local
cp packages/db/.env.template packages/db/.env
```

2. **Create the database:**

```bash
psql -U postgres -c "CREATE DATABASE shadow_dev;"
```

3. **Fill in your `.env` files** (see [Environment Variables](#environment-variables) below).

4. **Push the schema:**

```bash
npm run db:push
```

5. **Start development servers:**

```bash
# All services (frontend + server; sidecar excluded by default)
npm run dev

# Or individually
npm run dev --filter=frontend    # http://localhost:3000
npm run dev --filter=server      # http://localhost:4000
npm run dev --filter=sidecar     # http://localhost:8080
```

---

## Environment Variables

### `apps/server/.env`

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `BETTER_AUTH_SECRET` | Yes | Secret for session auth (use `"dev-secret"` locally) |
| `GITHUB_PERSONAL_ACCESS_TOKEN` | Yes | PAT with `repo` and `read:org` scopes |
| `NODE_ENV` | Yes | `development` or `production` |
| `AGENT_MODE` | Yes | `local` or `remote` |
| `WORKSPACE_DIR` | Local mode | Absolute path for the agent's workspace |
| `PINECONE_API_KEY` | No | Pinecone API key for semantic search |
| `PINECONE_INDEX_NAME` | No | Pinecone index name (default `"shadow"`) |
| `GITHUB_CLIENT_ID` | No | GitHub OAuth app client ID |
| `GITHUB_CLIENT_SECRET` | No | GitHub OAuth app client secret |

### `apps/frontend/.env.local`

| Variable | Required | Description |
|----------|----------|-------------|
| `NEXT_PUBLIC_SERVER_URL` | Yes | Server URL (default `http://localhost:4000`) |
| `NEXT_PUBLIC_VERCEL_ENV` | Yes | Set to `development` for local mode |
| `GITHUB_PERSONAL_ACCESS_TOKEN` | Yes | Same PAT as the server |
| `BETTER_AUTH_SECRET` | No | Must match the server value if using local OAuth |
| `GITHUB_CLIENT_ID` | No | GitHub OAuth client ID |
| `GITHUB_CLIENT_SECRET` | No | GitHub OAuth client secret |
| `DATABASE_URL` | No | Required if running auth API routes locally |

### `packages/db/.env`

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `DIRECT_URL` | Yes | Direct DB URL (same as above for local dev) |

---

## Development Commands

### Day-to-Day

```bash
npm run dev              # Start frontend + server in dev mode
npm run build            # Build all packages and apps
npm run lint             # Lint everything
npm run format           # Prettier formatting
npm run check-types      # TypeScript type-check
```

### Database

```bash
npm run generate         # Regenerate Prisma client
npm run db:push          # Push schema to database (dev)
npm run db:push:reset    # Reset database & push schema (destructive)
npm run db:studio        # Open Prisma Studio GUI
npm run db:migrate:dev   # Create and apply migrations
```

### Targeted Builds

```bash
npm run build --filter=frontend
npm run build --filter=server
npm run build --filter=sidecar
```

---

## Execution Modes

Shadow abstracts execution behind a mode layer controlled by `NODE_ENV` and `AGENT_MODE`.

### Local Mode

- Direct filesystem execution on the host machine.
- File operations and terminal commands run in `WORKSPACE_DIR`.
- Best for development and testing.

### Remote Mode

- Hardware-isolated execution in **Kata QEMU** containers on Kubernetes.
- The **sidecar** service runs inside each micro-VM, exposing file and terminal APIs.
- True VM-level isolation via the QEMU hypervisor.
- Requires **Amazon Linux 2023** nodes with Kata Containers installed.
- Orchestrated through AWS EKS with the `kata-qemu` runtime class.

---

## Tool System

Shadow agents have access to a rich set of built-in tools:

### File Operations

| Tool | Description |
|------|-------------|
| `read_file` | Read file contents, optionally by line range |
| `edit_file` | Create or modify files with validation |
| `search_replace` | Precise find-and-replace within files |
| `delete_file` | Delete a file safely |
| `list_dir` | List directory contents |

### Code Search

| Tool | Description |
|------|-------------|
| `grep_search` | Regex-based pattern matching across files |
| `file_search` | Fuzzy filename search |
| `semantic_search` | AI-powered semantic code search (requires Pinecone) |

### Terminal

| Tool | Description |
|------|-------------|
| `run_terminal_cmd` | Execute shell commands with real-time streaming output |

### Knowledge & Task Management

| Tool | Description |
|------|-------------|
| `todo_write` | Create and update structured task lists |
| `add_memory` | Store repository-specific knowledge |
| `list_memories` | Retrieve stored memories by category |
| `remove_memory` | Delete a specific memory |

### MCP Integration

Shadow supports external tools via the **Model Context Protocol** (MCP), enabling dynamic tool discovery and execution from third-party servers.

---

## Database Schema

Shadow uses PostgreSQL with Prisma ORM. Core models:

| Model | Purpose |
|-------|---------|
| `User` | Authentication, settings, GitHub app connections |
| `Session` / `Account` / `Verification` | Auth infrastructure (BetterAuth) |
| `Task` | Central entity for an AI agent work session |
| `ChatMessage` | Streaming messages with metadata and tool usage tracking |
| `Todo` | Structured task items with real-time WebSocket updates |
| `Memory` | Repository-specific knowledge with categorization |
| `CodebaseUnderstanding` | Shadow Wiki content storage |
| `RepositoryIndex` | Tracks indexing state for semantic search |
| `TaskSession` | Links tasks to execution sessions |

### Key Relationships

```
User ──< Task ──< ChatMessage
              ├──< Todo
              ├──< Memory
              └──> CodebaseUnderstanding
```

---

## Project Structure

```
apps/
  frontend/
    app/                 Next.js App Router pages & API routes
      (home)/            Home / dashboard
      api/               REST endpoints (auth, tasks, github, models)
      auth/              Authentication page
      tasks/[taskId]/    Task detail view
    components/          React components (chat, sidebar, tools, UI)
    hooks/               Custom React hooks
    lib/                 Utilities, auth config, API helpers

  server/
    src/
      agent/             AI agent core
        chat.ts          Chat message handling
        llm/             LLM integration, streaming, observability
        mcp/             Model Context Protocol manager
        system-prompt.ts System prompt construction
        tools/           Tool implementations + prompt templates
      execution/         Execution mode abstraction
        local/           Local filesystem execution
        remote/          Kata container execution
        k8s/             Kubernetes pod specs
      files/             File operation utilities
      github/            GitHub API client
      indexing/          Code indexing, Tree-sitter, Shadow Wiki
      initialization/    Task startup lifecycle
      middleware/        Auth, error handling
      routes/            Express HTTP routes
      services/          Business logic (checkpoints, etc.)
      socket.ts          Socket.IO event handlers
      webhooks/          GitHub webhook handlers

  sidecar/
    src/
      api/               REST endpoints for file & terminal ops
      utils/             Logging, security helpers

packages/
  db/                    Prisma schema, migrations, generated client
  types/                 Shared TypeScript types (chat, tools, MCP, UI)
  command-security/      Command parsing, validation, security levels
  eslint-config/         Shared ESLint configuration
  typescript-config/     Shared tsconfig base files
```

---

## Security

- **Command Validation** — All terminal commands pass through `@repo/command-security` for parsing, security-level assessment, and path-traversal protection.
- **Workspace Boundaries** — File operations are confined to the designated workspace directory.
- **Container Isolation** — Remote mode uses Kata QEMU containers for hardware-level VM isolation.
- **API Key Management** — Keys stored in browser cookies with per-provider validation.
- **Non-root Containers** — Both server and sidecar Docker images run as non-root users.

---

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Write your changes with proper TypeScript types.
4. Run `npm run lint` and `npm run check-types`.
5. Test in both local and remote modes where applicable.
6. Submit a pull request.

---

## Authors

- [Ishaan Dey](https://ishaand.com) — [X](https://x.com/ishaandey_)
- [Rajan Agarwal](https://www.rajan.sh/) — [X](https://x.com/_rajanagarwal)
- [Elijah Kurien](https://www.elijahkurien.com/) — [X](https://x.com/ElijahKurien)

---

## License

MIT
