# Linkdrop MCP Setup, Authentication & Rules

This guide covers connecting AI assistants and coding agents to Linkdrop's hosted MCP server at `https://linkdrop.bio/mcp`.

## Endpoint & Transport

- **URL:** `https://linkdrop.bio/mcp`
- **Transport:** Stateless Streamable HTTP (`POST /mcp` with `Content-Type: application/json`)
- **Supported MCP protocol versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Rate limit:** 100 MCP requests per minute per credential

Because the endpoint is stateless, `GET /mcp` returns `405 Method Not Allowed`. MCP clients communicate over JSON-RPC `POST` requests.

## Authentication

Linkdrop supports two authentication modes on `https://linkdrop.bio/mcp`:

### 1. OAuth 2.1 (Auto-Discovered)

MCP clients that support OAuth (such as Claude, ChatGPT, and Grok) discover Linkdrop's authorization metadata automatically:

- Protected resource metadata: `https://linkdrop.bio/.well-known/oauth-protected-resource`
- Authorization server metadata: `https://linkdrop.bio/.well-known/oauth-authorization-server`

During sign-in, the user selects a Linkdrop workspace/organization and approves the requested scopes. Active OAuth grants can be reviewed and revoked anytime inside Linkdrop under **Schedule → Agents & API**.

### 2. Scoped API Key (`Authorization: Bearer`)

For CLI coding agents, CI jobs, or direct REST requests, create an API key in [Linkdrop](https://linkdrop.bio/dashboard) under **Schedule → Agents & API**.

Each key belongs to a single workspace and is restricted to the scopes chosen at creation time:

| Scope | Grants access to |
| --- | --- |
| `schedule:read` | Accounts, sets, media library, posts, analytics, best times |
| `schedule:write` | Upload media, create/update/delete posts |
| `flows:read` | Flow connections, schema, examples, posts, resources, validate, flows, contacts, analytics |
| `flows:write` | Create/update/publish/pause/delete flows, update contacts |
| `pages:read` | Pages list, page content, component schemas, page analytics |
| `pages:write` | Add/update/remove/reorder components, publish pages |

The MCP server filters `tools/list` and `resources/list` to match the credential's granted scopes.

> Never print, log, or commit a Linkdrop API key (`ld_live_*`). Store it in an environment variable such as `LINKDROP_API_KEY`.

---

## Client Configuration Examples

### Claude Code
```sh
claude mcp add --transport http linkdrop https://linkdrop.bio/mcp \
  --header "Authorization: Bearer ld_live_YOUR_API_KEY"
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.linkdrop]
url = "https://linkdrop.bio/mcp"
bearer_token_env_var = "LINKDROP_API_KEY"
```

```sh
export LINKDROP_API_KEY="ld_live_YOUR_API_KEY"
```

### Gemini CLI
```sh
gemini mcp add --transport http linkdrop https://linkdrop.bio/mcp \
  -H "Authorization: Bearer ld_live_YOUR_API_KEY"
```

### Cursor / Generic Remote MCP JSON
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

## MCP Resources

Read these resources directly from the MCP server when planning complex tasks:

| URI | Name | Purpose |
| --- | --- | --- |
| `linkdrop://guide` | Linkdrop Agent Guide | Operating rules across Schedule, Flows, and Pages |
| `linkdrop://flows/schema` | Linkdrop Flows Schema & Limits | Complete trigger types, node definitions, and channel limits |
| `linkdrop://flows/examples` | Linkdrop Flows Feature Showcase Recipes | Ready-to-adapt validated flow definitions |

---

## Core Operational Rules

### General
- **Look IDs up; never guess them.** Accounts, sets, flows, files, pages, and components all have list endpoints.
- **Draft when in doubt.** When asked to prepare or suggest content, save a draft and report what is ready. Publish, schedule, or activate only what the user asked to ship.
- **Idempotent creation.** Pass a client-generated UUID as `id` on `schedule_create_post`, `flows_create`, and `flows_create_quick`. Retrying the same request returns the existing record with `alreadyCreated: true` instead of creating duplicates.
- **Inspect warnings.** Check `warnings`, `warning`, `publishWarning`, and `ignored` in tool responses and surface anything important to the user.
- **Strict fields.** Unknown fields are rejected by name rather than silently ignored.

### Schedule
- Pass `profileIds` or `setId`, never both. Target only the accounts the user asked for. Accounts with `needsReconnect` or `switchedOff` cannot be posted to.
- `timing` is `"draft"` (default), `"later"` (requires `scheduledAt`), or `"now"`.
- Times without an explicit timezone offset (e.g., `2026-12-24T09:00`) are interpreted in the workspace's configured `timeZone`. If the workspace has no timezone set, include an ISO offset.
- Web URLs in Instagram or TikTok captions are not clickable—use a Flow or link-in-bio page instead.
- Comment-trigger CTAs (e.g., *"Comment GUIDE"*) belong only on Instagram and Facebook targets that have an attached `flowId`, not in shared cross-platform captions.
- A draft warning with `blocking: true` must be fixed before the post can publish.
- Never resend a post while its status is `publishing`; Linkdrop reconciles uncertain platform responses automatically.
- If a post enters `may_have_published`, ask the user to verify on the social account before retrying with `confirmResend: true`.
- Videos are not transcoded automatically: use MP4 for LinkedIn and Bluesky (both reject MOV).

### Flows
- Flows support **Instagram Professional** accounts and **Facebook Pages (Messenger)**.
- Use `flows_create_quick` for standard *"comment a keyword, get a link"* automations.
- Specify `post` as a post ID from `flows_list_posts`, `"next_post"`, or `"next_reel"`. Omitting `post` leaves it as `"scheduled"`, ready to attach via `targets[profileId].flowId` on a scheduled post.
- Keywords match the entire comment or message (case-insensitive): *"GUIDE please"* does not match `GUIDE`.
- `story_reply`, `story_mention`, `live_comment_keyword`, and `follower_check` are Instagram-only. On Facebook Pages, `comment_keyword` covers posts, Reels, and Live comments, and `dm_keyword` covers Messenger DMs.
- Updating `definition` replaces the entire flow graph. Start from `flows_get` and pass its `versionId` and `revision`.
- Editing a live flow edits only its draft; call `flows_publish` with `publishDraft: true` to push changes live. Active participants finish the version they started.

### Pages
- All edits target the page draft. Setting `publish: true` or calling `pages_publish` publishes the entire draft, including edits made by teammates.
- Always send the latest `draftVersion` as `expectedDraftVersion`. On `conflict`, reload with `pages_get` and reapply.
- Sending an array field (such as link `items`) replaces the entire array—preserve each item's `id` so click analytics remain intact.
- Call `pages_get_component_schema` before adding a component and replace all sample text (`sampleContent: true` blocks publishing).

### Actions Only Available in the Dashboard
Connecting social accounts, creating account sets, choosing the workspace timezone, creating or deleting a page, editing a page's handle/domain/theme, uploading page images or flow files, replying in the inbox, deleting media library files, and managing billing plans happen in [Linkdrop Dashboard](https://linkdrop.bio/dashboard).
