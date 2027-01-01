# AnonSession Plugin & Agent Skill

Official agent plugin for [AnonSession](https://anonsession.com) — anonymous guest sessions and progressive account upgrades that work alongside WorkOS, Clerk, Auth0, Better Auth, Auth.js, Supabase, Firebase, or no auth at all.

## What's included

- **Guest MCP (`anonsession-guest`)** — connects to `https://anonsession.com/mcp/guest` without sign-in. Fetch integration guides, create a sandbox project, or check its status.
- **Account MCP (`anonsession`)** — connects to `https://anonsession.com/mcp` via Streamable HTTP with OAuth 2.1 + PKCE (`projects:read`, `projects:ops:read`, `projects:write`, `credits:checkout`).
  - Inspect project context, balances, daily usage, sessions, claims, safe settings, and webhook delivery logs.
  - Fetch full inline Markdown integration guides for 26 topics and all 13 SDKs.
  - Update allowed origins and session lifetimes with two-step confirmation, send test webhooks, configure low-balance alerts, and create credit checkouts.
- **`add-guest-sessions` skill (`skills/add-guest-sessions/SKILL.md`)** — detects your app's framework and existing auth provider, wires guest session creation + local zero-hop JWKS verification + idempotent `onMerge`/`onPromote` claim handlers, and verifies security boundaries.

## Install

### Cursor

In Cursor chat, run `/add-plugin`, search for `anonsession` in the Marketplace, and select **AnonSession** by **Bytewave**. If the listing is unavailable, install from a local checkout instead.

To install locally on macOS or Linux, copy the plugin files from the root of this checkout, then reload Cursor. Use a real directory because Cursor can reject symlinks outside its local plugins folder.

```bash
dest="$HOME/.cursor/plugins/local/anonsession"
mkdir -p "$dest"
cp -R .cursor-plugin assets skills mcp.json "$dest/"
```

Cursor reads [mcp.json](mcp.json) and the [add-guest-sessions skill](skills/add-guest-sessions/SKILL.md) from the plugin. In **Cursor Settings → Tools & MCP**, approve the servers you need.

- `plugin-anonsession-anonsession-guest` works without sign-in.
- `plugin-anonsession-anonsession` prompts you to complete OAuth to manage existing projects.

In a new chat, try `Use add-guest-sessions to let visitors save a draft before signing up and keep it after sign-in.`

### Claude Code

```text
/plugin marketplace add bytewaveco/anonsession-plugin
/plugin install anonsession@anonsession
```

### Grok Build

Install directly from GitHub in the terminal after reviewing the plugin.

```bash
grok plugin install bytewaveco/anonsession-plugin --trust
```

For clients that support a marketplace plugin at the repository root, you can also use the chat commands below.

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

In your client config, add `https://anonsession.com/mcp/guest` for guest access or `https://anonsession.com/mcp` for account access. You can configure both. See [anonsession.com/mcp](https://anonsession.com/mcp/) for one-click setup prompts and client configs.

## Links

- [Privacy](https://anonsession.com/privacy/)
- Documentation: https://anonsession.com/docs/
- Remote MCP setup: https://anonsession.com/mcp/
- No-account Guest MCP: `https://anonsession.com/mcp/guest` (`create_project`, `get_guest_project_status`, `get_integration_guide`)
- Official SDKs (13 languages): https://github.com/bytewaveco/anonsession-sdk
- Official Examples (Next.js, Nuxt 4, SvelteKit, Astro, Expo, AI SDK, TanStack Start, Vite + React, Hono on Cloudflare, FastAPI): https://github.com/bytewaveco/anonsession-examples
- Full LLM playbook: https://anonsession.com/llms-full.txt
