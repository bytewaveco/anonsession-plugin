# AnonSession Plugin & Agent Skill

Official agent plugin for [AnonSession](https://anonsession.com) — anonymous guest sessions and progressive account upgrades that work alongside WorkOS, Clerk, Auth0, Better Auth, Auth.js, Supabase, Firebase, or no auth at all.

## What's included

- **Remote MCP server (`.mcp.json`)** — connects to `https://anonsession.com/mcp` via Streamable HTTP with OAuth 2.1 + PKCE (`projects:read`, `projects:ops:read`, `projects:write`, `credits:checkout`).
  - Inspect project context, balances, daily usage, sessions, claims, safe settings, and webhook delivery logs.
  - Fetch full inline Markdown integration guides for 26 topics and all 13 SDKs.
  - Update allowed origins and session lifetimes with two-step confirmation, send test webhooks, configure low-balance alerts, and create credit checkouts.
- **`add-guest-sessions` skill (`skills/add-guest-sessions/SKILL.md`)** — detects your app's framework and existing auth provider, wires guest session creation + local zero-hop JWKS verification + idempotent `onMerge`/`onPromote` claim handlers, and verifies security boundaries.

## Install

### Claude Code

```text
/plugin marketplace add bytewaveco/anonsession-plugin
/plugin install anonsession@anonsession
```

### Grok Build

```text
/plugin marketplace add bytewaveco/anonsession-plugin
/plugin install anonsession@anonsession
```

### Codex / Open Agent Skills

Install the skill directly into your skills directory:

```bash
git clone --depth 1 https://github.com/bytewaveco/anonsession-plugin.git /tmp/anonsession-plugin
cp -R /tmp/anonsession-plugin/skills/add-guest-sessions ~/.codex/skills/add-guest-sessions
```

And add the remote MCP server (`https://anonsession.com/mcp`) in your client config. See [anonsession.com/mcp](https://anonsession.com/mcp/) for one-click setup prompts and client configs.

## Links

- Documentation: https://anonsession.com/docs/
- Remote MCP setup: https://anonsession.com/mcp/
- No-account Guest MCP: `https://anonsession.com/mcp/guest` (`create_project`, `get_guest_project_status`, `get_integration_guide`)
- Official SDKs (13 languages): https://github.com/bytewaveco/anonsession-sdk
- Official Examples (Next.js, Nuxt 4, SvelteKit, Astro, Expo, AI SDK, TanStack Start, Vite + React, Hono on Cloudflare, FastAPI): https://github.com/bytewaveco/anonsession-examples
- Full LLM playbook: https://anonsession.com/llms-full.txt
