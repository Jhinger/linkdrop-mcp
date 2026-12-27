# Linkdrop MCP Server

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server and API documentation for **[Linkdrop](https://linkdrop.bio)** — the all-in-one workspace for social media scheduling (**Schedule**), Instagram & Facebook Messenger DM automation (**Flows**), and design-first link-in-bio pages (**Pages**).

[Website](https://linkdrop.bio) · [MCP Endpoint](https://linkdrop.bio/mcp) · [Agent Skill](https://linkdrop.bio/skill.md) · [Skills Repo](https://github.com/Jhinger/linkdrop-skills) · [Free Social Media Tools](https://linkdrop.bio/tools)

---

## Overview

Connect Claude, ChatGPT, Grok, Claude Code, Codex, Gemini CLI, Cursor, or any Streamable HTTP MCP client directly to your Linkdrop workspace. With **40 MCP tools** and **3 MCP resources**, your AI assistant can:

- **Schedule (`schedule_*`)** — Draft, schedule, publish, and measure posts across **9 social platforms**: Instagram, Facebook, TikTok, YouTube, LinkedIn, Threads, X, Pinterest, and Bluesky, including per-platform captions, settings, media uploads, best posting times, and analytics.
- **Flows (`flows_*`)** — Build, validate, publish, and manage comment-to-DM and inbox automation flows for **Instagram Professional** accounts and **Facebook Pages (Messenger)**, attach flows directly to scheduled posts, manage captured CRM contacts and tags, and inspect flow analytics.
- **Pages (`pages_*`)** — Inspect, add, update, reorder, remove, and publish structured components on your **[Linkdrop Pages](https://linkdrop.bio)** (with custom domains and QR codes), and track page views and clicks.

## Server Details

| Property | Value |
| --- | --- |
| **MCP Endpoint** | `https://linkdrop.bio/mcp` |
| **Transport** | Stateless Streamable HTTP (`POST /mcp`) |
| **MCP Protocol Versions** | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| **Authentication** | OAuth 2.1 (auto-discovered via `/.well-known/oauth-protected-resource`) or Bearer API key (`ld_live_*`) |
| **REST API Base URL** | `https://linkdrop.bio/api/v1` |
| **Rate Limits** | 100 MCP requests/min (REST: 120 reads + 40 writes/min per key) |
| **Agent Skill** | `https://linkdrop.bio/skill.md` ([`Jhinger/linkdrop-skills`](https://github.com/Jhinger/linkdrop-skills)) |

---

## Quick Setup

### OAuth Clients (Recommended — No API Key Needed)

#### Claude (claude.ai & Claude Desktop)
1. Open **Plugins → Add → Add custom connector**.
2. Paste `https://linkdrop.bio/mcp` and choose **Add**.
3. Choose **Connect**, then sign in to [Linkdrop](https://linkdrop.bio) and select your organization.

#### ChatGPT
1. Turn on **Developer Mode** and open **Settings → Apps & Connectors → Create**.
2. Paste `https://linkdrop.bio/mcp` as the **MCP Server URL** and select **OAuth**.
3. Choose **Create**, then approve access on Linkdrop's authorization screen.

#### Grok
1. Open `grok.com/connectors` (or **Connect Apps** in the Grok app) and choose **New Connector → Custom**.
2. Paste `https://linkdrop.bio/mcp` as the remote MCP server URL.
3. Sign in to Linkdrop and pick your organization.

---

### Coding Agents & CLI Clients (API Key)

Create a scoped API key in [Linkdrop](https://linkdrop.bio/dashboard) under **Schedule → Agents & API** (`schedule:read`, `schedule:write`, `flows:read`, `flows:write`, `pages:read`, `pages:write`). Never commit or log your API key.

#### Claude Code
```sh
claude mcp add --transport http linkdrop https://linkdrop.bio/mcp \
  --header "Authorization: Bearer ld_live_YOUR_API_KEY"
```

#### OpenAI Codex
Add Linkdrop to `~/.codex/config.toml`:

```toml
[mcp_servers.linkdrop]
url = "https://linkdrop.bio/mcp"
bearer_token_env_var = "LINKDROP_API_KEY"
```

Export the key in your shell profile (outside the config file):

```sh
export LINKDROP_API_KEY="ld_live_YOUR_API_KEY"
```

#### Gemini CLI
```sh
gemini mcp add --transport http linkdrop https://linkdrop.bio/mcp \
  -H "Authorization: Bearer ld_live_YOUR_API_KEY"
```

#### Cursor / Generic Remote MCP Config
```json
{
  "mcpServers": {
    "linkdrop": {
      "url": "https://linkdrop.bio/mcp",
      "headers": {
        "Authorization": "Bearer ld_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

## Available Tools (40)

Tools exposed in a session are filtered automatically to the scopes granted to the OAuth token or API key.

### Schedule (13 tools)
| Tool | Scope | Description |
| --- | --- | --- |
| `schedule_list_accounts` | `schedule:read` | List connected social accounts and Pinterest boards |
| `schedule_list_sets` | `schedule:read` | List saved account sets |
| `schedule_list_media` | `schedule:read` | Paginate files in the workspace media library |
| `schedule_upload_media` | `schedule:write` | Upload an image or video from a public `https` URL or base64 |
| `schedule_start_media_upload` | `schedule:write` | Initiate a multipart upload for large files (up to 128 MB) |
| `schedule_complete_media_upload` | `schedule:write` | Complete a multipart upload and register the media file |
| `schedule_list_posts` | `schedule:read` | List posts by status and order with cursor pagination |
| `schedule_get_post` | `schedule:read` | Get a single post and per-platform publishing results |
| `schedule_create_post` | `schedule:write` | Draft, schedule, or publish a post across one or more platforms |
| `schedule_update_post` | `schedule:write` | Update caption, timing, media, or per-account target settings |
| `schedule_delete_post` | `schedule:write` | Delete a draft/scheduled post or remove Linkdrop's record of a live post |
| `schedule_get_analytics` | `schedule:read` | Retrieve 7–90 day account and post performance metrics |
| `schedule_get_best_times` | `schedule:read` | Get top-performing posting windows for selected accounts |

### Flows (18 tools)
| Tool | Scope | Description |
| --- | --- | --- |
| `flows_list_connections` | `flows:read` | List Instagram accounts and Facebook Pages connected to Flows |
| `flows_get_schema` | `flows:read` | Read all triggers, node types, channel capabilities, and limits |
| `flows_get_examples` | `flows:read` | Fetch validated flow recipes by ID, category, feature, or channel |
| `flows_list_posts` | `flows:read` | List recent posts/Reels on an Instagram or Facebook connection |
| `flows_list_resources` | `flows:read` | List downloadable resources/files available for flow messages |
| `flows_validate` | `flows:read` | Validate a flow definition before saving or publishing |
| `flows_list` | `flows:read` | List workspace flows and live/draft status |
| `flows_get` | `flows:read` | Read a flow's full definition, `versionId`, and `revision` |
| `flows_create_quick` | `flows:write` | Create a comment-to-DM or keyword-to-link flow in a single call |
| `flows_create` | `flows:write` | Create a custom multi-step flow from a validated definition |
| `flows_update` | `flows:write` | Update a flow's draft definition with optimistic concurrency |
| `flows_publish` | `flows:write` | Publish a flow or promote draft edits live |
| `flows_pause` | `flows:write` | Pause a live flow |
| `flows_list_contacts` | `flows:read` | Filter and paginate contacts captured by flows |
| `flows_list_contact_tags` | `flows:read` | List tags currently used across contacts |
| `flows_get_contact` | `flows:read` | Inspect one contact's answers, goals, tags, and history |
| `flows_update_contact` | `flows:write` | Update a contact's tags, notes, email, phone, or custom fields |
| `flows_get_analytics` | `flows:read` | Retrieve flow execution and conversion analytics |

### Pages (9 tools)
| Tool | Scope | Description |
| --- | --- | --- |
| `pages_list` | `pages:read` | List Linkdrop link-in-bio pages in the workspace |
| `pages_get` | `pages:read` | Read a page's full component tree, `draftVersion`, and `canonicalUrl` |
| `pages_get_component_schema` | `pages:read` | List component types or inspect exact fields for a type/variant |
| `pages_add_component` | `pages:write` | Add a structured component to a page draft |
| `pages_update_component` | `pages:write` | Merge or replace content and style overrides on a component |
| `pages_remove_component` | `pages:write` | Remove a component from a page draft |
| `pages_reorder_components` | `pages:write` | Reorder components on a page |
| `pages_publish` | `pages:write` | Publish the current page draft live |
| `pages_get_analytics` | `pages:read` | Read page views and link click analytics |

### MCP Resources (3)
- `linkdrop://guide` — Core operational rules and cross-product launch checklist
- `linkdrop://flows/schema` — Complete Flows trigger, node, and channel limits schema
- `linkdrop://flows/examples` — Curated, validated Flows showcase recipes

---

## Agent Skill

Pair the MCP server with the official **Linkdrop Agent Skill** so coding agents follow platform limits, draft-by-default rules, idempotency UUIDs, and cross-product launch patterns automatically:

```sh
# Via skills.sh (Claude Code, Codex, Cursor, Gemini CLI, Windsurf, and more)
npx skills add Jhinger/linkdrop-skills

# Or download the live hosted SKILL.md directly from Linkdrop
mkdir -p ~/.agents/skills/linkdrop && \
  curl -fsSL https://linkdrop.bio/skill.md -o ~/.agents/skills/linkdrop/SKILL.md
```

---

## Documentation

- [MCP Setup, Authentication & Rules](docs/mcp-setup.md) — OAuth discovery, scoped keys, client configs, and agent rules
- [REST API v1 Reference](docs/rest-api.md) — Endpoints, media uploads, all 9 platform formats & settings, and error codes
- [End-to-End Workflows](docs/workflows.md) — Complete recipes combining Schedule, Flows, and Pages

## Links

- **Linkdrop:** https://linkdrop.bio
- **Dashboard:** https://linkdrop.bio/dashboard
- **Agent Skills Repository:** https://github.com/Jhinger/linkdrop-skills
- **Free Creator & Social Media Tools:** https://linkdrop.bio/tools
- **Platform Comparisons:** https://linkdrop.bio/compare
- **About:** https://linkdrop.bio/about
- **Privacy Policy:** https://linkdrop.bio/privacy
- **Terms of Service:** https://linkdrop.bio/terms

## License

MIT — see [LICENSE](LICENSE).
