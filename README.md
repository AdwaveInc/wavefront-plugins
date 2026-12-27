# Wavefront for AI agents

[Wavefront](https://getwavefront.com) plans, writes, checks and publishes content for your
site. With this plugin your agent can read the content calendar, ask the strategist to change
the plan, draft and revise posts, send approved work to your site, and read your Search
Console, Bing and AI-answer data. Every draft goes through Wavefront's fact and quality checks,
and the agent asks you before it spends credits, publishes or approves anything. It can approve
a draft only if you check **Approve content** when you sign in; that is off by default.

Every host in this repository connects the same remote MCP server and loads the same skill:

| Setting | Value |
| --- | --- |
| MCP server | `https://getwavefront.com/mcp` (Streamable HTTP) |
| Sign-in | OAuth 2.1 with PKCE; dynamic client registration and client ID metadata documents; scopes `mcp:read mcp:write` |
| Without OAuth | `Authorization: Bearer <workspace key>`; an owner creates the key in the web app (Settings → API and MCP) |
| Registry name | `com.getwavefront/wavefront` on the [official MCP Registry](https://registry.modelcontextprotocol.io) |

This repository holds no keys or secrets. Sign-in opens a browser page. Your plans, drafts and
data stay in your Wavefront workspace.

## Install

**Claude Code**

```sh
claude plugin marketplace add AdwaveInc/wavefront-plugins
claude plugin install wavefront@wavefront
```

Then run `/mcp` and choose **Authenticate** once.

**Claude (web, desktop, mobile)**: Customize → Connectors → Add custom connector →
`https://getwavefront.com/mcp`.

**ChatGPT**: Plugins → + → Add custom MCP server → `https://getwavefront.com/mcp`, OAuth.

**Codex**

```sh
codex plugin marketplace add AdwaveInc/wavefront-plugins
```

then install **Wavefront** from `/plugins`. For the server alone: `codex mcp add wavefront --url
https://getwavefront.com/mcp`, then `codex mcp login wavefront`.

**Cursor**: Settings → Plugins → add from GitHub → `AdwaveInc/wavefront-plugins`. For a local
copy: `ln -s "$PWD" ~/.cursor/plugins/local/wavefront` and reload the window.

**Grok Build**: reads this repository's root `plugin.json` and `mcp.json`.

**Gemini CLI**

```sh
gemini extensions install https://github.com/AdwaveInc/wavefront-plugins
```

**VS Code and GitHub Copilot**

```sh
code --add-mcp '{"name":"wavefront","type":"http","url":"https://getwavefront.com/mcp"}'
```

**Kiro**

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=wavefront&config=%7B%22url%22%3A%22https%3A%2F%2Fgetwavefront.com%2Fmcp%22%7D)

Then sign in when Kiro opens the browser page.

**OpenClaw**

```sh
openclaw mcp add wavefront --url https://getwavefront.com/mcp --transport streamable-http
openclaw mcp login wavefront
```

OpenClaw also installs this repository as a bundle: it reads the Claude, Codex and Cursor
manifests.

**Hermes Agent**: add to `~/.hermes/config.yaml`, then run `hermes mcp login wavefront`:

```yaml
mcp_servers:
  wavefront:
    url: https://getwavefront.com/mcp
    auth: oauth
```

and add the skill with `hermes skills tap add AdwaveInc/wavefront-plugins`.

**Any other skill-aware agent**: `npx skills add AdwaveInc/wavefront-plugins`.

**Windsurf, Zed, Cline, Goose and other MCP hosts**: add the server URL above as a
remote (Streamable HTTP) server. A host that only runs local servers can use
`npx -y mcp-remote https://getwavefront.com/mcp`.

## What's inside

| Path | For |
| --- | --- |
| `plugin.json`, `mcp.json` | [Agent Plugins 1.0](https://agent-plugins.org): Codex and ChatGPT (with `extensions.com.openai`), Cursor, Kiro, Grok Build |
| `.cursor-plugin/plugin.json` | Cursor Marketplace |
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin and the `wavefront` marketplace (also Copilot CLI, OpenClaw bundles) |
| `.agents/plugins/marketplace.json` | Codex repo marketplace |
| `gemini-extension.json` | Gemini CLI extension |
| `server.json` | Official MCP Registry entry |
| `skills/wavefront/SKILL.md` | The [Agent Skill](https://agentskills.io) every host loads: when to use Wavefront, its tools and the rules the agent follows |
| `llms-install.md` | Install steps for agents that install servers themselves (Cline) |

## Try it

- "What's on the content calendar for the next two weeks, and what's already drafted?"
- "Write a post about <topic> for Friday. Check it isn't a repeat of something we've published
  or planned first."
- "What did Search Console and Bing show this month, and what does Wavefront suggest we do
  about it?"

## Develop

`node scripts/validate.mjs` checks every manifest against its host's rules, and checks that
they all use the same name, version and server URL. `claude plugin validate --strict .` and
`mcp-publisher validate` check the Claude and registry manifests. CI runs all three.

The skill covers what the instructions on
[getwavefront.com/docs/mcp](https://getwavefront.com/docs/mcp) do, and adds `search`, `fetch` and
the settings page link. When one changes, check the other.

A release bumps `version` in every manifest and in the skill, adds a CHANGELOG entry, and pushes
a `v<version>` tag. The tag publishes `server.json` to the MCP Registry.

Docs: [connect an agent](https://getwavefront.com/docs/mcp) · [help](https://getwavefront.com/help) ·
[privacy](https://getwavefront.com/privacy) · [terms](https://getwavefront.com/terms) · support@getwavefront.com

## License

MIT, © Adwave.
