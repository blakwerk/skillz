# Metricool — integration guide (default bridge)

The canonical reference for any skill that publishes, schedules, or reads analytics through
Metricool. In this fork Metricool is the **default scheduling bridge**. WoopSocial
(`integrations/woopsocial.md`) is kept as an alternate bridge for anyone who uses it instead.

> Exact tool names, field schemas and the metric catalogue live in the Metricool MCP's own tool
> descriptions. Treat those as the source of truth; this guide captures the durable contract
> and how skills should use it. Re-verify field names before relying on them (verify-quarterly).

## Connecting

- **Claude (web, desktop, Cowork):** Settings → Connectors → Metricool → sign in with the
  Metricool account that owns the brand.
- **Claude Code:** add the same remote MCP server, or use the connector from a claude.ai project.
- Each Metricool **brand** has a `blogId`. Discover it with `getBrandSettings`; never guess it,
  and never post one brand's content to another brand.

## Capability surface

- **Brand settings** — `getBrandSettings`: brands, `blogId`, connected networks, time zone.
- **Scheduled posts** — `getScheduledPosts` (list a date range), `createScheduledPost`,
  `updateScheduledPost`, `createScheduledPostForReview` / `sendScheduledPostForReview`
  (approval flow, needs a team plan).
- **Analytics** — `getAnalyticsAvailableMetrics` (the catalogue: discover metric ids here, never
  from memory), then `getAnalyticsDataByMetrics` for a brand and a date range.
- **Best time** — `getBestTimeToPostByNetwork` for the networks it accepts. It is Metricool's
  own model; label it as such and prefer the account's fixed slots when the profile has them.

There is **no delete tool**, and skills in this fork never delete in Metricool by any route
(see "Never delete" below).

## Post contract (createScheduledPost)

- `info` is a JSON object: `text`, `media` (public URLs), `providers` (`[{"network": …}]`),
  `publicationDate` `{dateTime, timezone}` (the brand's IANA zone), `autoPublish`, `draft`, and a
  `<network>Data` object for **every** provider listed (empty if nothing to set).
- **Delivery:** `autoPublish: true` publishes at the scheduled time. `false` sends a push to the
  Metricool mobile app for a manual post. `draft: true` saves it unscheduled for a human to
  finish.
- **Instagram:** `type` is `POST` (image or carousel), `REEL`, `TRIAL_REEL` or `STORY`.
  `TRIAL_REEL` is shown to non-followers first. `isAiGenerated` is one flag per post.
- **TikTok:** `privacyOption`, `title`, `isAigc` (video only).
- **YouTube:** `type` `short` or `video`, `title`, `privacy`, `madeForKids` (required),
  `category`, `isAiGeneratedContent` (realistic synthetic people or events only).
- **Pinterest:** needs an image and a `boardId`. **Bluesky:** 300-character text limit.
  **X:** one post, never split into a thread; the tool reports over-length errors.
- **Media links:** any public URL. Google Drive and Dropbox links are copied into Metricool
  (Drive must be linked in the Metricool account, and the file shared anyone-with-link).
  Short-lived export URLs (for example Canva exports) are fine, because Metricool copies them.
- The response carries a `plannerUrl` and the post `id`.

## Changing a scheduled post

`updateScheduledPost` replaces the whole post: send the full `info` (as `getScheduledPosts`
returned it) with only the changed fields edited. The update **changes the post id and keeps the
uuid**, so record the new id. There is no undo.

## Never delete

Nothing is deleted in Metricool by any skill, by any tool. If a post is wrong and can't be fixed
with an update, flag it for a human with: title, brand, date and time, auto-publish on or off,
the deadline, and the planner link
(`https://app.metricool.com/planner/calendar?blogId=<blogId>`).

## Analytics

- Discover metric ids per network with `getAnalyticsAvailableMetrics`, then pull them for a date
  range with `getAnalyticsDataByMetrics`. Coverage differs by network and changes; read what the
  catalogue offers today instead of restating a list.
- Report numbers exactly as returned. A missing metric is a gap to flag, not a zero.
- For anything Metricool doesn't return (DMs, link clicks outside its smart links, sales), use
  the native app, GA4/UTM, or ask the user once. Never fabricate a number.

## How skills should use this (contract)

1. `getBrandSettings` — confirm `blogId` and time zone (Step 0). If the connector is missing,
   produce a schedule table and say how to connect; never pretend to post.
2. `getScheduledPosts` for the period — never double-book a slot the user filled, and never
   create a post that already exists.
3. Pre-publish checks pass (specs, captions, AI labels, compliance).
4. Create one post first and read the response; then the rest.
5. Delivery: `autoPublish: true`, `draft: false`. On a hand-made request, a post due within 24
   hours goes in as `draft: true` instead, and the run says so. Fully automated runs (the user
   asked for no review) skip that rule and auto-publish everything.
6. Record every post id and the planner link.
7. Fix with `updateScheduledPost`. Never delete.

## Pointers

- Skills that operationalize this: `schedule-on-metricool` (the procedure),
  `scheduling-and-queue` (the general entry point), `review-performance` and
  `analytics-and-reporting` (measurement). Registry row: `tools/REGISTRY.md`.
- Alternate bridge: `integrations/woopsocial.md`.
