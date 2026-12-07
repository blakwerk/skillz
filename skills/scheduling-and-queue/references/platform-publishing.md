# Platform Publishing Constraints

What each platform requires *at publish time* — media, formats, and rules that cause a schedule
to fail or a post to look wrong. Metricool needs a `<network>Data` object per provider and
rejects posts that miss required fields, but the **content and media still have to be valid for
the platform**, so check these before scheduling.

> Specs change. Treat these as the durable shape and re-verify exact numbers against the
> Metricool tool descriptions, its error messages, and the platforms' current docs.

## Across all platforms

- **AI-generated media must be disclosed.** Set the flags in the Metricool post:
  `isAiGenerated` (Instagram), `isAigc` (TikTok video), `isAiGeneratedContent` (YouTube, for
  realistic synthetic people or events), `isAiGenerated` (Pinterest). Follow the brand's rules
  elsewhere. (EU AI Act transparency obligations apply broadly — keep disclosure on.)
- **Media:** public URLs (Drive, Dropbox, export links); Metricool copies the file. Still
  ensure resolution/aspect/length fit the target platform.

## Instagram

- Formats: single image or carousel (`POST`), Reels (`REEL`), Trial Reels (`TRIAL_REEL`, shown
  to non-followers first), Stories (`STORY`).
- Aspect ratios: 1:1, 4:5 (portrait feed), 9:16 (Reels). Avoid odd crops.
- Caption ~2,200 chars; hashtags categorize, not boost — keep to a handful.
- **No clickable links in captions** → use "link in bio." Don't schedule a clickable-link CTA.
- Publishing requires a Business/Creator account connection.

## TikTok

- Video, 9:16 vertical.
- **AI-disclosure required** — set `isAigc` on video posts.
- Keywords in the caption aid search; the video carries the message.
- Some native features (trending sounds) aren't settable via API — don't promise them.

## LinkedIn

- Image, document (carousel-style PDF), or video; or text-only.
- ~3,000 chars; format with whitespace for dwell.
- External links in-body can suppress reach — consider link-in-first-comment (a common tactic).
- Posting target can be a person or a company page — confirm which account.

## X / Twitter

- 280 chars free (longer with Premium); media supported.
- One post per call; never split into a thread. Length limits depend on the account's X
  subscription — Metricool returns the error; relay it without rewriting the text.
- Keep hashtags minimal (0–2).

## Facebook

- Page posting; image/video/link; long text allowed.
- Links are clickable. Hashtags largely ineffective.

## Pinterest

- A Pin needs an **image (or video)**, a **destination link**, and a **board**.
- Keyword-rich title/description drive discovery (SEO), not hashtags.
- Strong genuine traffic driver — the link matters.

## YouTube

- Video upload (Shorts = vertical/square up to ~3 min; long-form = 16:9), with title + description.
- Description is searchable — front-load keywords and any link.
- Community posts are a separate, lighter format.

## Threads

- Text (~500 chars) with optional media; **single post only** — no chains, polls, voice, or
  GIFs via the API. A "thread" chain is manual.
- **One topic tag**, not hashtags — Threads limits to one.
- Links are clickable but conversation-first content wins; see `threads-post`.

## Bluesky

- Text (~300 chars) with optional media; links clickable.
- Casual, community-forward register — lead with the point (see `text-post-and-microblog`).
- Metricool enforces the 300-character limit; don't retry an over-length post unchanged.

## Pre-schedule checklist

- [ ] Media meets the target platform's format/aspect/length.
- [ ] Caption within the platform's limit; links handled correctly (bio vs clickable).
- [ ] Required account type connected (e.g., IG Business).
- [ ] AI media disclosure on where required.
- [ ] Required `<network>Data` fields present (YouTube title + madeForKids, Pinterest board).
- [ ] Batch fits plan and network limits.
