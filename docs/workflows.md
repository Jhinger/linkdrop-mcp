# End-to-End Linkdrop Workflows

Common multi-step workflows for AI agents using the [Linkdrop MCP server](https://linkdrop.bio/mcp) or REST API (`https://linkdrop.bio/api/v1`).

---

## 1. Launch Across Schedule, Flows, and Pages

> Prompt: *"Launch my winter guide on Tuesday: schedule it on Instagram and LinkedIn, DM the guide to anyone who comments GUIDE on Instagram, and add the link to my Linkdrop page."*

1. **Discover IDs and timing**
   - Call `schedule_list_accounts` to get the Instagram and LinkedIn `profileIds`.
   - Call `flows_list_connections` to get the matching Instagram `connectionId`.
   - Call `schedule_get_best_times` with the target `profileIds` to pick a high-performing Tuesday slot.
2. **Create the Instagram comment-to-DM flow (attached later)**
   - Call `flows_create_quick` with a client-generated UUID `id`, `triggerKind: "comment_keyword"`, `keyword: "GUIDE"`, `linkTitle`, and `linkUrl`.
   - Omit `post` so the flow stays in `"scheduled"` mode until attached to the upcoming post.
3. **Schedule the cross-platform post with a channel-specific caption**
   - Call `schedule_create_post` with a client-generated UUID `id`, `timing: "later"`, and `scheduledAt: "2026-12-29T09:00"`.
   - Put the general caption (with the clickable URL for LinkedIn) in top-level `caption`.
   - Put the *"Comment GUIDE..."* CTA and `flowId` strictly inside `targets[instagramProfileId]` so LinkedIn never tells people to comment for a DM.
4. **Update the Linkdrop page**
   - Call `pages_list`, then `pages_get` to read the current `draftVersion` and existing link items (preserving every item's `id`).
   - Call `pages_update_component` (or `pages_get_component_schema` followed by `pages_add_component`) with `expectedDraftVersion`. Keep `publish: false` unless the user explicitly asked to publish immediately.
5. **Report back clearly**
   - Share the scheduled time (with workspace `timeZone`), the trigger keyword (`GUIDE`), the page's `canonicalUrl`, any warnings returned, and whether anything remains in draft.

---

## 2. Build and Validate a Multi-Step Instagram or Facebook Messenger Flow

For flows beyond a quick comment-to-link trigger (such as multi-turn email capture, conditional branching, tagging contacts, or Messenger DM flows):

1. Call `flows_list_connections` to identify whether the target connection is `instagram` or `facebook`.
2. Call `flows_get_schema` with `channel` to check channel-specific rules:
   - Instagram supports `story_reply`, `story_mention`, `live_comment_keyword`, and `follower_check`, and measures message limits in **bytes**.
   - Facebook Pages use `comment_keyword` (posts, Reels, and Live) and `dm_keyword` (Messenger), and measure message limits in **characters**.
3. Call `flows_get_examples` to pull a close starting recipe.
4. Construct the `definition` (`trigger`, `participation`, `entryNodeId`, `nodes`) using descriptive step IDs (for example, `"ask_email"`, `"deliver_guide"`).
5. Call `flows_validate` and resolve every item in `details.issues` until `valid: true`.
6. Call `flows_create` with a client-generated UUID `id`.
7. If the user asked to go live, call `flows_publish` (or leave as a draft for review).

---

## 3. Update an Existing Live Flow Safely

Modifying a live flow edits its draft without interrupting contacts currently moving through the published version:

1. Call `flows_get` to retrieve the latest `document`, `versionId`, and `revision`.
2. Modify the full `document` cleanly (remember `definition` replaces the whole graph).
3. Call `flows_validate` on the updated definition.
4. Call `flows_update` passing `versionId` and `revision`. If `flow_changed` (409) is returned, re-read with `flows_get` and re-apply your edits.
5. When the user approves going live, call `flows_publish` with `publishDraft: true`.

---

## 4. Upload a Large Video and Schedule It

For videos larger than 50 MB (up to 128 MB), use multipart uploads:

1. Call `schedule_start_media_upload` with `{ "name": "launch-reel.mp4", "contentType": "video/mp4", "bytes": 75497472 }`.
2. Upload each chunk of size `partBytes` via HTTP `PUT` to each presigned URL in `uploadUrls` within 1 hour.
3. Call `schedule_complete_media_upload` with the returned `mediaId`.
4. Pass `[mediaId]` in `schedule_create_post` (note: use MP4 rather than MOV if targeting LinkedIn or Bluesky).

---

## 5. Safe Recovery on Uncertain Publishes

- If a post has `status: "publishing"`, wait rather than resending—Linkdrop automatically checks the target platform for a few minutes to reconcile timeouts.
- If a post returns `may_have_published` or lists accounts under `unsureOn`, ask the user to confirm on that social profile whether the post appeared. If it did not appear, resend with `confirmResend: true`; if it did appear, remove that account from the retry.
