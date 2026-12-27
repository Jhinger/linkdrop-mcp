# Linkdrop REST API v1 Reference

Base URL: `https://linkdrop.bio/api/v1`

All request and response bodies use JSON (`Content-Type: application/json`). Authenticate with a scoped API key generated in [Linkdrop](https://linkdrop.bio/dashboard) under **Schedule → Agents & API**:

```sh
curl https://linkdrop.bio/api/v1/schedule/accounts \
  -H "Authorization: Bearer $LINKDROP_API_KEY"
```

- **Rate limits:** 120 read requests and 40 write requests per minute per API key.
- **Pagination:** List responses include `nextCursor` when more items exist; pass it back as the `cursor` query parameter (or `cursorId` + `cursorAt` on contact listings).
- **Body parity with MCP:** REST request bodies accept the same fields as the corresponding MCP tool, minus path parameters (`:id`, `:componentId`).

---

## Endpoints

### Schedule

| Purpose | MCP Tool | HTTP Request | Query Params |
| --- | --- | --- | --- |
| List connected accounts & Pinterest boards | `schedule_list_accounts` | `GET /schedule/accounts` | |
| List saved account sets | `schedule_list_sets` | `GET /schedule/sets` | |
| List media library files | `schedule_list_media` | `GET /schedule/media` | `limit`, `cursor` |
| Upload media via URL or base64 | `schedule_upload_media` | `POST /schedule/media` | |
| Start a multipart media upload | `schedule_start_media_upload` | `POST /schedule/media/upload-url` | |
| Finish a multipart media upload | `schedule_complete_media_upload` | `PUT /schedule/media/upload-url` | |
| List posts | `schedule_list_posts` | `GET /schedule/posts` | `status`, `order`, `limit`, `cursor` |
| Get one post & results | `schedule_get_post` | `GET /schedule/posts/:id` | |
| Draft, schedule, or publish a post | `schedule_create_post` | `POST /schedule/posts` | |
| Update a post | `schedule_update_post` | `PATCH /schedule/posts/:id` | |
| Delete a post | `schedule_delete_post` | `DELETE /schedule/posts/:id` | `recordOnly` |
| Post and account analytics | `schedule_get_analytics` | `GET /schedule/analytics` | `days`, `detail` |
| Best posting times | `schedule_get_best_times` | `GET /schedule/best-times` | `profileIds` |

### Flows

| Purpose | MCP Tool | HTTP Request | Query Params |
| --- | --- | --- | --- |
| List Instagram & Facebook Page connections | `flows_list_connections` | `GET /flows/connections` | |
| Read triggers, nodes, and channel limits | `flows_get_schema` | `GET /flows/schema` | `channel` |
| Read validated flow recipes | `flows_get_examples` | `GET /flows/examples` | `id`, `category`, `feature`, `channel`, `full` |
| List recent posts/Reels on an account | `flows_list_posts` | `GET /flows/posts` | `connectionId`, `kind`, `cursor` |
| List files/resources flows can send | `flows_list_resources` | `GET /flows/resources` | |
| Validate a flow definition | `flows_validate` | `POST /flows/validate` | |
| List flows | `flows_list` | `GET /flows` | |
| Get full flow definition | `flows_get` | `GET /flows/:id` | |
| Create a quick keyword-to-link flow | `flows_create_quick` | `POST /flows/quick` | |
| Create a flow from a full definition | `flows_create` | `POST /flows` | |
| Update a flow's draft | `flows_update` | `PATCH /flows/:id` | |
| Publish a flow or draft | `flows_publish` | `POST /flows/:id/publish` | |
| Pause a live flow | `flows_pause` | `POST /flows/:id/pause` | |
| Delete an unused draft flow | *(REST only)* | `DELETE /flows/:id` | |
| List captured contacts | `flows_list_contacts` | `GET /flows/contacts` | `search`, `tag`, `email`, `attention`, `state`, `flowId`, `connectionId`, `includeCatalog`, `cursorId`, `cursorAt` |
| List contact tags | `flows_list_contact_tags` | `GET /flows/contacts/catalog` | |
| Get one contact | `flows_get_contact` | `GET /flows/contacts/:id` | `cursorId`, `cursorAt` |
| Update contact tags, notes, fields | `flows_update_contact` | `PATCH /flows/contacts/:id` | |
| Flow performance analytics | `flows_get_analytics` | `GET /flows/analytics` | `days`, `flowId` |

### Pages

| Purpose | MCP Tool | HTTP Request | Query Params |
| --- | --- | --- | --- |
| List pages | `pages_list` | `GET /pages` | |
| Get one page with components | `pages_get` | `GET /pages/:id` | |
| Get component schema | `pages_get_component_schema` | `GET /pages/components` | `type`, `variant` |
| Add a component | `pages_add_component` | `POST /pages/:id/components` | |
| Update a component | `pages_update_component` | `PATCH /pages/:id/components/:componentId` | |
| Remove a component | `pages_remove_component` | `DELETE /pages/:id/components/:componentId` | `publish`, `expectedDraftVersion` |
| Reorder components | `pages_reorder_components` | `POST /pages/:id/components/reorder` | |
| Publish a page draft | `pages_publish` | `POST /pages/:id/publish` | |
| Page views and clicks | `pages_get_analytics` | `GET /pages/:id/analytics` | `range` |

---

## Schedule: Posts, Media & Platform Settings

### Creating a Post

```json
POST /api/v1/schedule/posts
{
  "id": "3f0c1f5e-6c1f-4a53-9d0b-2f7f3c0e9a11",
  "caption": "Our winter guide is here.",
  "profileIds": ["<instagram-account-id>", "<linkedin-account-id>"],
  "mediaIds": ["<media-id>"],
  "timing": "later",
  "scheduledAt": "2026-12-24T09:00",
  "targets": {
    "<instagram-account-id>": {
      "caption": "Our winter guide is here. Comment GUIDE and we'll send it to you.",
      "flowId": "<flow-id>",
      "settings": { "firstComment": "What are you making first?" }
    }
  }
}
```

- Up to **20 media files** and **10,000 characters** (subject to tighter per-platform caps).
- `PATCH /schedule/posts/:id` merges changes; `targets` merges account by account. Pass `null` to clear a single field or clear all overrides for an account (`targets[profileId]: null`).
- Post statuses: `"draft"`, `"scheduled"`, `"publishing"`, `"published"`, `"failed"`.
- Analytics spans **7 to 90** `days`. Metrics a platform does not provide return `null`, never `0`.

### Media Uploads

Supported formats: **JPEG, PNG, WebP, GIF, MP4, MOV** (use MP4 for LinkedIn and Bluesky).

- **Remote URL (`sourceUrl`):** Public `https` URL — images up to **30 MB**, videos up to **50 MB**.
- **Base64 (`base64`):** Up to **10 MB**.
- **Large multipart upload (up to 128 MB):**
  1. `POST /schedule/media/upload-url` with `name`, `contentType`, and `bytes`.
  2. `PUT` each chunk of `partBytes` to its presigned URL in `uploadUrls` within 1 hour.
  3. `PUT /schedule/media/upload-url` with `mediaId` to finalize.

### Platform Formats & `targets[profileId].settings`

- **Instagram:**
  - Formats: `"post"` (1–20 images/videos, not 1 video alone; caption ≤ 2,200) | `"reel"` (1 video; caption ≤ 2,200) | `"story"` (1 image or 1 video; no caption).
  - Settings: `firstComment` (string ≤ 2,200; post/reel), `collaborators` (string ≤ 100; post/reel), `tags` (string ≤ 700; post/reel), `grid` (boolean, default `true`; reel while `trial` is `false`), `trial` (boolean, default `false`; reel), `graduation` (`"manual"` | `"performance"`, default `"manual"`; reel while `trial` is `true`), `aiLabel` (boolean, default `false`; post/reel).
  - User tag coordinates on an Instagram `"post"`: each username in `settings.tags` also requires `tagPlaces: { "<mediaId>": [{ "name": "maya", "x": 0.4, "y": 0.6 }] }` (`x`, `y` in `[0, 1]`; videos take `name` alone; `"reel"` only needs `settings.tags`).
- **Facebook:**
  - Formats: `"post"` (1–10 images, 1 video, or text only; caption ≤ 10,000) | `"reel"` (1 video; caption ≤ 10,000).
  - Settings: `firstComment` (string ≤ 2,200).
- **TikTok:**
  - Formats: `"video"` (1 video; caption ≤ 2,200) | `"photos"` (1–20 images; caption ≤ 4,000).
  - Settings: `title` (string ≤ 90; photos), `draft` (boolean, default `false`), `privacy` (`"everyone"` | `"followers"` | `"friends"` | `"self"`; required while `draft` is `false`), `comments` (boolean, default `false`), `duet` (boolean, default `false`; video), `stitch` (boolean, default `false`; video), `disclosure` (`"none"` | `"own"` | `"branded"` | `"both"`, default `"none"`), `aiLabel` (boolean, default `false`), `music` (boolean, default `false`; photos). Non-draft settings apply only while `draft` is `false`.
- **YouTube:**
  - Formats: `"short"` (1 video; caption ≤ 5,000) | `"video"` (1 video; caption ≤ 5,000) — YouTube classifies based on video aspect ratio and duration.
  - Settings: `title` (string ≤ 100; required), `visibility` (`"public"` | `"unlisted"` | `"private"`, default `"public"`), `kids` (boolean, default `false`), `tags` (string ≤ 500), `category` (`"people"` | `"travel"` | `"entertainment"` | `"education"` | `"howto"` | `"sports"` | `"music"` | `"pets"` | `"science"`, default `"people"`), `altered` (boolean, default `false`), `notify` (boolean, default `true`).
- **LinkedIn:**
  - Formats: `"post"` (1–20 images, 1 video, or text only; caption ≤ 3,000).
  - Settings: `firstComment` (string ≤ 2,200).
- **Threads:**
  - Formats: `"post"` (1–20 images/videos or text only; caption ≤ 500).
  - Settings: `firstComment` (string ≤ 500), `topic` (string ≤ 50), `replies` (`"everyone"` | `"followers"` | `"following"` | `"mentioned"`, default `"everyone"`).
- **X:**
  - Formats: `"post"` (1–4 images, 1 video, or text only; caption ≤ 280).
  - Settings: `firstComment` (string ≤ 280), `replies` (`"everyone"` | `"following"` | `"verified"` | `"subscribers"` | `"mentioned"`, default `"everyone"`), `aiLabel` (boolean, default `false`), `partnership` (boolean, default `false`).
- **Pinterest:**
  - Formats: `"pin"` (1 image; caption ≤ 800) | `"carousel"` (2–5 images; caption ≤ 800) | `"video"` (1 video; caption ≤ 800).
  - Settings: `board` (board ID from `schedule_list_accounts`; required), `title` (string ≤ 100), `link` (string ≤ 2,048).
- **Bluesky:**
  - Formats: `"post"` (1–4 images, 1 video, or text only; caption ≤ 300).
  - Settings: `firstComment` (string ≤ 300), `replies` (`"everyone"` | `"following"` | `"followers"` | `"mentioned"` | `"nobody"`, default `"everyone"`), `quotes` (boolean, default `true`), `linkCard` (boolean, default `true`), `language` (ISO code or `"none"`, default `"none"`), `warning` (`"none"` | `"sexual"` | `"nudity"` | `"porn"` | `"graphic"`, default `"none"`).

---

## Flows Payloads

### Quick Flow (`POST /api/v1/flows/quick`)

```json
{
  "id": "9b1f7d1c-1b0e-4a53-8a8e-0f6b2f1f7c22",
  "name": "Winter guide",
  "connectionId": "<from /flows/connections>",
  "triggerKind": "comment_keyword",
  "keyword": "GUIDE",
  "post": "next_post",
  "collectEmail": true,
  "emailPrompt": "Where should we send it? Reply with your email.",
  "deliveryText": "Here you go!",
  "linkTitle": "Open the guide",
  "linkUrl": "https://example.com/guide"
}
```

- Publishes immediately unless `publish: false` is passed. If the workspace cannot publish (for example, missing plan or unverified email), the flow is saved as a draft and `publishWarning` explains why.
- Custom flows use `POST /api/v1/flows` with `name`, `connectionId`, and `definition` (`trigger`, `participation`, `entryNodeId`, `nodes`). Always check `GET /flows/schema` and `POST /flows/validate` first.
- Message length is counted in **bytes** on Instagram and **characters** on Facebook Messenger (`GET /flows/schema` lists exact limits).

---

## Pages Payloads

### Updating a Component (`PATCH /api/v1/pages/:id/components/:componentId`)

```json
{
  "content": {
    "items": [
      {
        "id": "<existing-item-id>",
        "title": "Winter guide",
        "url": "https://example.com/guide"
      }
    ]
  },
  "expectedDraftVersion": 12,
  "publish": false
}
```

- `content` and `style_overrides` merge into existing values by default; set `mergeContent: false` to replace `content` completely.
- Add components via `POST /api/v1/pages/:id/components` with `type`, `variant`, `content`, and optional `index`.

---

## Error Codes

REST returns `{ "error": { "code", "message", "details"? } }`. MCP tools return `isError: true` with `{ "error": "<code>", "message", "details"? }`.

| Code | HTTP | Resolution |
| --- | --- | --- |
| `unauthorized` | 401 | API key or OAuth token is invalid or revoked. Re-authenticate. |
| `insufficient_scope` | 403 | Credential lacks the required scope or workspace lacks access to that product. |
| `plan_required` | 402 | Workspace plan does not cover the action. Inform the user. |
| `email_not_verified` | 403 | User must verify their account email address first. |
| `invalid_input` | 400 | Invalid field value; inspect `details` for exact fields and allowed values. |
| `invalid_post_settings` | 400 | Platform rejected the format or settings combination; see `details`. |
| `missing_scheduled_at` | 400 | `timing: "later"` requires `scheduledAt`. |
| `time_zone_needed` | 400 | Workspace has no timezone set; include an explicit offset in `scheduledAt`. |
| `invalid_flow_definition` | 422 | Flow graph failed validation; inspect `details.issues` hints. |
| `missing_version` | 400 | Include `versionId` and `revision` from `flows_get` when updating a flow definition. |
| `flow_changed` | 409 | Flow was modified concurrently; re-read with `flows_get` and retry. |
| `conflict` | 409 | Page draft changed concurrently; re-read with `pages_get` and retry. |
| `id_taken` | 409 | Idempotency `id` already belongs to another record; generate a new UUID. |
| `media_uploading` | 409 | Referenced media upload is incomplete; finish upload first. |
| `post_conflict` | 409 | Post state prevents that modification; check `message`. |
| `may_have_published` | 409 | Post may have gone live on accounts in `details`; confirm on platform before setting `confirmResend: true`. |
| `already_published` | 409 | Deleting in Linkdrop will not unpublish a live post; pass `recordOnly: true` to delete only Linkdrop's record. |
| `sample_content` | 400 | Component still contains placeholder copy; replace paths listed in `details.paths`. |
| `rate_limited` | 429 | Wait for the duration in `Retry-After`, then retry. |
