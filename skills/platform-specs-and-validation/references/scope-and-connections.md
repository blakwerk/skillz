# Scope, distinctions + connections

platform-specs-and-validation is the **cross-cutting publish-readiness skill** — it makes a post
correct on **every** network (fields, media rules, limits, AI labels) before it goes to
Metricool. It's the **keystone the format skills point to.**

## Honest scope (never violate)
- **Publish-readiness only** — it doesn't write or improve the creative and can't guarantee
  performance.
- **No dry-run validate in Metricool.** Check before creating; an error on the same input is
  final, so fix the input before resending.
- **Never delete.** A wrong scheduled post is fixed with `updateScheduledPost` or flagged for a
  human.
- **Declarations are truthful, not knobs** — AI labels, TikTok commercial-content flags, YouTube
  `madeForKids`. Never flipped to clear an error; they stay with the person.
- **Don't guess account values.** **Never fabricate metrics.** Re-verify the spec quarterly
  (`references/metricool-publish-spec.md`).

## Distinct from its siblings
- **platform-specs-and-validation (this)** — the cross-network field/media/check layer.
- **the per-platform format skills** (`tiktok-photo-mode`, `tiktok-video-publishing`,
  `threads-post`, `youtube-publishing-and-metadata`, `carousel-writer`, `reels-script`, …) — craft
  one platform's content; they point here for the check step.
- **scheduling-and-queue** / **schedule-on-metricool** — getting it on the calendar.
- `tools/integrations/metricool.md` — the shared bridge guide.

## Where this connects
- **Receives from:** every format skill and `content-calendar`.
- **Hands to:** `scheduling-and-queue` / `schedule-on-metricool`.
- **Supports:** `cross-platform-repurposing`, `weekly-content-batch` (Compliance step),
  `experimentation-and-ab-testing`, `analytics-and-reporting`.
