---
name: platform-specs-and-validation
description: >-
  Platform specs and pre-publish checks — per-platform requirements and the check-before-schedule
  step for multi-network fan-out through Metricool. Use when fanning a post out to several
  networks, when a post is getting rejected, when mapping the per-network data objects
  (instagramData, tiktokData, youtubeData, pinterestData, facebookData…) and their required
  fields, or to run the pre-publish checks before scheduling. Encodes the per-network type values,
  required fields, media rules and AI-label flags from the Metricool tool descriptions, so a post
  lands correctly on every network. Uses the CHECK framework. The keystone the per-platform format
  skills point to. The agent maps fields and fixes spec violations; truthful declarations
  (commercial content, made for kids, AI labels) are never flipped to clear an error; metrics
  never fabricated. Distinct from the per-platform format skills (one platform's content) and
  scheduling-and-queue (getting it on the calendar).
version: 2.0.0
---

# platform-specs-and-validation

The **cross-cutting publish-readiness skill** — make a post correct on **every** network
(required fields, media rules, limits, AI labels) before it goes to Metricool. It's the
**keystone the format skills point to.** The agent **maps fields + fixes spec violations +
checks**; content craft and human-judgment calls stay elsewhere.

## The POV: right the first time
Metricool takes one post with several `providers` and a `<network>Data` object for each. It has
**no dry-run validate call**: a missing required field or a media mismatch comes back as an
error on `createScheduledPost`, and an error on the same input is final. A post that goes out
wrong can only be fixed in place with `updateScheduledPost` while it is still scheduled, and is
never deleted. So **getting every network's fields right before the create call is the whole
game**: the right `type`, the required per-network fields, the media rules, account values
(Pinterest board, TikTok privacy) and truthful AI and commercial declarations.

## The framework: CHECK
(Depth: `references/the-check-framework.md`.)
- **C — Collect the networks + brand:** `getBrandSettings` for the brand's connected networks
  and time zone; one brand per post.
- **H — Hydrate per-network fields:** fill each network's data object (Instagram `type`; TikTok
  privacy and toggles; YouTube `title`, `type`, `privacy`, `madeForKids`; Pinterest `boardId`).
- **E — Enforce media + content rules:** Instagram needs media (REEL/TRIAL_REEL need video);
  YouTube needs video; Pinterest needs an image and a board; Bluesky text ≤300; X is one post.
  Split into separate posts where one content item can't fan out cleanly.
- **C — Confirm truthful declarations:** AI labels (`isAiGenerated`, `isAigc`,
  `isAiGeneratedContent`), TikTok commercial-content flags and YouTube `madeForKids` are **truthful
  declarations, not knobs** — never flipped to clear an error.
- **K — Knock it through:** create one post, read the response; fix and resend only what failed.

## The spec (verify-quarterly)
Per-network data objects, required fields, media rules and lifecycle facts:
`references/metricool-publish-spec.md`. Error → fix table and worked examples:
`references/validation-reference-and-recipes.md`. The Metricool tool descriptions and
`tools/integrations/metricool.md` are the source of truth; fields move.

## Honest scope (never violate)
- **This skill ensures publish-READINESS** — it doesn't write or improve the creative and can't
  guarantee performance.
- **No dry-run.** Check before creating; errors on the same input are final, so fix the input.
- **Never delete.** Fix with `updateScheduledPost` (full payload) or flag for a human.
- **Declarations stay truthful** — never flipped to get a post through; they stay with the
  person.
- **Don't guess account values** (Pinterest board: pass the numeric id or the exact board name).
  **Never fabricate metrics.** (Scope + connections: `references/scope-and-connections.md`.)

## Distinct from its siblings (route correctly)
**platform-specs-and-validation (this)** = the cross-network field/media/check layer ·
**the per-platform format skills** (`tiktok-photo-mode`, `tiktok-video-publishing`, `threads-post`,
`youtube-publishing-and-metadata`, `carousel-writer`, …) = craft one platform's content and point
here · **scheduling-and-queue** / **schedule-on-metricool** = getting it on the calendar ·
`tools/integrations/metricool.md` = the shared bridge guide this applies post by post.

## Where this connects
Receives from: every **format skill** and **content-calendar**. Hands to:
**scheduling-and-queue** / **schedule-on-metricool**. Supports: **cross-platform-repurposing**
(per-network variants as separate posts), **weekly-content-batch** (its Compliance step),
**experimentation-and-ab-testing** (valid variants).

## Definition of done
Every network confirmed in the brand; each network's data object complete (type / privacy /
board / title / madeForKids / AI labels as applicable); media and content rules satisfied, with
separate posts where fan-out conflicts; declarations truthful; one test create read before the
rest; fixes made in place, nothing deleted, nothing fabricated.
