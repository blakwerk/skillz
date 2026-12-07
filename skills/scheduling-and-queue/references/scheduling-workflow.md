# Scheduling Workflow

The order of operations for getting finished posts onto the calendar without a mess.

## Delivery modes (Metricool)

- **Scheduled, auto-publish** (`autoPublish: true`, `draft: false`) — the default. Goes out at
  the exact datetime in the brand's time zone.
- **Draft** (`draft: true`) — saved, not scheduled. Used, on hand-made requests, for anything due within 24 hours of
  the request, so a human sees it before it goes out.
- **Manual via app** (`autoPublish: false`) — Metricool sends a push to the mobile app and a
  human posts it. Use only when a network or feature needs a hand (for example a trending sound
  that can't be set via the API) or the user asks.
- **Review flow** (`createScheduledPostForReview`) — only when the user wants named reviewers
  to approve; needs a Metricool team plan.

## Order of operations

1. **Connect** — `getBrandSettings`; confirm `blogId` and time zone.
2. **Media** — get every file to a public link.
3. **Check** — pre-publish checks per network.
4. **Calendar** — `getScheduledPosts`; no double-booking, no duplicates.
5. **Create** — one post first, read the response, then the rest.
6. **Record** — post ids, planner link; report.

## Time zones

A time with no time zone is a bug. Use the brand's IANA zone from `getBrandSettings`, resolve
relative times ("tomorrow morning") to an exact datetime, and echo times back with the zone.

## Batches

- Check the whole set first, then schedule. No per-post confirmation prompt.
- Show the user a summary table after scheduling (count, networks, date range, ids, drafts).
- If a batch runs into a plan or network limit, say so and propose how to handle it; don't
  silently drop posts.

## Never double-post

- Check `getScheduledPosts` for an equivalent post before creating.
- On partial failure, track which posts succeeded (by id) and re-attempt only the failures.
- Never "retry to be safe" a create call whose result you didn't read.

## Errors

- Surface the actual error. Metricool errors on the same input are final: fix the input, don't
  resend it unchanged.
- Validation failures → fix the post. Connection failures → say so and point the user to
  reconnect Metricool.

## Fixing a scheduled post

- `updateScheduledPost` with the full `info` as `getScheduledPosts` returned it, only the
  changed fields edited. Keep `carouselTags` and other fields you didn't mean to change.
- The update changes the id and keeps the uuid; record the new id.
- Never delete. If an update can't fix it, flag it for a human with title, brand, date and
  time, auto-publish on or off, deadline and planner link.
