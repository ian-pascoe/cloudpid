<p align="center">
  <img src="apps/web/public/icon.svg" alt="" width="128" height="128">
</p>

# cloudpid

> [!NOTE]
> **Archived / Decommissioned.** This project is no longer deployed or actively developed. The repository remains public as a reference implementation of a durable coding-agent harness, its Cloudflare Workers/Durable Objects architecture, and the documentation and engineering practices built around it.

_Pronounced "cloud-pi-d"._

The pi coding agent, running all the time on Cloudflare. It recreates the owner's local pi harness (tools, skills, roles, extensions, MCP, and conversation model) with Sessions hosted in Durable Objects, so agent runs survive restarts, deploys, and closed laptops and can be steered from a phone or a desk.

## Architecture

```text
Browser (web UI, PWA) ──Access──▶ Main Worker ──WS─────▶ Session DO (per Session)
                                       │                    ├─ pi-durable Harness (SQLite)
                                       │                    ├─ browser tool ─▶ Browser Worker (BrowserHost DO)
                                       │                    └─ RemoteCodemodeSandbox ─▶ Codemode Sandbox Worker
                                       ├──────────────▶ Registry DO (singleton)
                                       ├──────────────▶ McpHost DO (per Environment) ─▶ McpWorker ─▶ Container MCP bridge
                                       ├──────────────▶ Trigger DO (per Trigger; alarm) ─▶ Registry, Session DO
                                       ├──/mcp────────▶ McpWorker (McpServer) ─▶ Registry, Sessions
                                       └──────────────▶ Workspace DO (per Workspace)
                                                            ├─ @cloudflare/computer Workspace (SQLite VFS)
                                                            ├─ Worker Shell backend (just-bash, Worker Loader)
                                                            └─ Container backend ─▶ Container (computerd + mise)
```

## Harness Engineering Showcase

If you are reading this repository to inspect the agent harness and system design, the most interesting areas are:

- **Durable agent host & crash recovery** ([`apps/server/src/session/`](apps/server/src/session/), [`docs/architecture/overview.md`](docs/architecture/overview.md)): Each Session runs a `pi-durable` Harness backed by Durable Object SQLite with heartbeat alarms, restart-limit handling where human waits (approvals, secret prompts, OAuth sign-ins) count as progress across hibernation, and append-only versioned SQLite migrations guarded in CI.
- **Effect v4 at the system boundary** ([`packages/effect-durable/`](packages/effect-durable/), [ADR-0003](docs/adr/0003-effect-around-pi-durable.md)): Each Durable Object maintains a `ManagedRuntime` with typed `Context.Service` layers, Effect Schema → JSON Schema tool definitions (`defineEffectTool`), prompt-cache-preserving frozen system prompt sections (`frozenSection`), and cancellation bridging between Chord contexts and Effect fibers.
- **Dual-backend workspaces & containers** ([`packages/computer-env/`](packages/computer-env/), [`apps/server/src/workspace/`](apps/server/src/workspace/), [`apps/sandbox-image/`](apps/sandbox-image/), [`docs/architecture/container.md`](docs/architecture/container.md)): Fast file and shell operations run in-isolate on `@cloudflare/computer`'s SQLite VFS and Worker Shell, while commands needing real toolchains route transparently to per-Workspace Cloudflare Containers (`computerd` + `mise`) with FUSE mounts, environment Builds, snapshots, idle shutdown, and Container cost tracking.
- **Sandboxed Code Mode & deferred tool discovery** ([`apps/codemode-sandbox/`](apps/codemode-sandbox/), [`packages/extensions/`](packages/extensions/), [`docs/architecture/agent-capabilities.md`](docs/architecture/agent-capabilities.md)): Model-authored scripts execute in an isolated QuickJS Worker (`CodemodeSandbox`), tools are loaded on demand via `tool_search`, and extensions add subagent orchestration, context management, encrypted Secrets with output scrubbing, web search/fetch, and agent-proposed settings changes gated by human Approval.
- **End-to-end MCP client, host, Apps, and `/mcp` server** ([`packages/mcp/`](packages/mcp/), [`apps/mcp-worker/`](apps/mcp-worker/), [`apps/app-sandbox/`](apps/app-sandbox/), [`packages/pi-cloudpid/`](packages/pi-cloudpid/), [`docs/architecture/mcp.md`](docs/architecture/mcp.md)): An era-agnostic MCP core over the official SDK, a stateless `McpEngine` isolated in its own Worker, per-Environment `McpHost` DOs, OAuth sign-in via a public client metadata document and callback outside Cloudflare Access, a secretless cross-origin App sandbox for MCP Apps and agent-authored Visuals, and cloudpid's own `/mcp` endpoint with local `pi` session import.
- **Browser automation, Triggers, Diffs & PWA** ([`apps/browser/`](apps/browser/), [`apps/server/src/trigger/`](apps/server/src/trigger/), [`apps/web/`](apps/web/), [`packages/protocol/`](packages/protocol/)): Per-session `BrowserHost` DO with human Browser Handoff, scheduled Trigger DOs, inline diff review with annotations, and an installable React PWA with Web Push notifications.
- **Agent-ready architecture & decision records** ([`docs/architecture/`](docs/architecture/overview.md), [`docs/adr/`](docs/adr/), [`GLOSSARY.md`](GLOSSARY.md), [`AGENTS.md`](AGENTS.md)): 20 settled architecture specifications, 56 Architecture Decision Records for hard-to-reverse choices, a canonical domain glossary kept in sync with code, infrastructure-as-code with Alchemy ([`infra/`](infra/alchemy.run.ts)), and focused Vite+ / `effect-tsgo` / workerd test suites.

## Repository Layout

```text
infra/                    Alchemy stack: Workers, DOs, Container, Access, CI tokens
apps/server/              Main Worker (Session, Registry, McpHost, Trigger DOs) & Workspaces Worker
apps/codemode-sandbox/    Isolated QuickJS Worker for codemode execution
apps/app-sandbox/         Secretless cross-origin sandbox Worker for MCP Apps and Visuals
apps/browser/             Browser Worker (BrowserHost DO + Container previews)
apps/mcp-worker/          Stateless McpEngine (MCP SDK) and cloudpid's /mcp server entrypoint
apps/web/                 Vite + React PWA
apps/sandbox-image/       Container Dockerfile (computerd, mise, base toolchains) and bootstrap
packages/effect-durable/  Effect ↔ pi-durable adapters, frozen sections, SQLite migration runner
packages/computer-env/    ComputerExecutionEnv bridging VFS, Worker Shell, and Container backends
packages/extensions/      Modular agent extensions (subagents, context, todo, web, secrets, browser, visuals, …)
packages/protocol/        Session socket protocol, Registry RPCs, conversation-view projection
packages/config/          Typed settings Schema, model roles, shared toolchain configs
packages/mcp/             Era-agnostic MCP core, OAuth helpers, and shared types
packages/pi-cloudpid/     Local pi extension (/cloudpid) for importing sessions to cloudpid
packages/telemetry/       Structured tracing and usage/cost accounting
```

## Docs

- [`docs/architecture/`](docs/architecture/overview.md): settled system design across 20 area specifications.
- [`docs/adr/`](docs/adr/): 56 Architecture Decision Records.
- [`GLOSSARY.md`](GLOSSARY.md): canonical domain terminology used across code, docs, and UI.
- [`docs/development/`](docs/development/): local development, Workers constraints, testing, and dependency notes.
- [`AGENTS.md`](AGENTS.md): repository conventions and working rules for coding agents.

## Local Reference Setup

The live deployment has been torn down, but the codebase remains runnable locally with Node, pnpm (pinned in `package.json`'s `packageManager` and `mise.toml`), and Docker with `buildx` for the Container image. Vite+ (`vp`) is installed as a devDependency:

```sh
pnpm install
pnpm run check                                     # format, lint, typecheck, test
pnpm --filter @cloudpid/infra run dev              # workerd on http://localhost:1337
pnpm --filter @cloudpid/web run dev                # web UI, proxied to the dev server
```
