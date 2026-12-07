# Scope, distinctions + connections

tiktok-photo-mode is a **format-execution skill** — it produces a TikTok-native Photo Mode carousel
(craft for completion) **and** the exact Metricool PHOTO publish config. The agent writes the **plan +
overlay copy + caption + config**; the **images are made by a human or an image skill**; **Metricool
publishes the native PHOTO post.**

## Honest scope (never violate)
- **The agent writes the slide-by-slide plan, text-overlay copy, caption, and publish config.** The
  **images themselves are produced by a human or an image skill** (`image-prompt`/`ideogram`/`nano-banana`) —
  **Metricool does not generate images.**
- **Metricool publishes the native PHOTO post** (a TikTok photo post (images in `media`, `tiktokData`), (public media URL; Metricool copies the file) and **sets TikTok's AI label (`isAigc`).** **Edit = fix in place** with `updateScheduledPost` while it's scheduled; never delete.
- **Disclosure flags set truthfully** — `commercialContentThirdParty` when a third party paid/gifted, `commercialContentOwnBrand`
  when promoting your own brand. Never set them falsely to look organic.
- **Never promise virality / a "5×".** Photo mode is **high-ceiling but niche-dependent**, outnumbered ~5:1
  by video with declining average per-post performance. **Never fabricate metrics** — read native analytics.
- **Verify-quarterly** the format limits + algorithm weighting (`references/photo-mode-2026-reality.md`).

## Distinct from its siblings
- **tiktok-photo-mode (this)** — the **TikTok-native PHOTO carousel** (completion craft + the Metricool
  PHOTO publish config: privacyOption, autoAddMusic, disclosure flags, autoPublish).
- **tiktok-script** — the **TikTok VIDEO script** (a TikTok video post (`tiktokData`); duet/stitch/cover apply there, not here).
- **carousel-writer** — **cross-platform carousel copy craft** (IG/LinkedIn-leaning); this skill is the
  TikTok-native execution + publish layer.
- **reels-script** / **youtube-shorts** — **video** formats.
- **caption-writer** / **hook-writer** — supply the **caption + overlay lines** this skill arranges.

## Where this connects
- **Reads first:** `brand-profile` (niche/voice), `goals-and-kpis` (saves/comments/follows/reach).
- **Copy:** `hook-writer` (slide-1 hook), `caption-writer` (caption + CTA), `brand-profile` (voice).
- **Images (external to Metricool):** `image-prompt`/`ideogram`/`nano-banana` (the slides), `carousel-writer`
  (if adapting a cross-platform carousel down to 9:16).
- **Publish:** `scheduling-and-queue → Metricool` (native PHOTO), `platform-specs-and-validation`
  (pre-publish checks + the field rules), `content-calendar`.
- **Reuse/measure:** `content-recycling` (adapt to IG carousel / Pinterest), `analytics-and-reporting`
  (native completion/saves readout), `experimentation-and-ab-testing` (A/B hooks/first slide). **Images stay external.**
