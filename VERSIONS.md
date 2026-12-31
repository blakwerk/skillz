# Versions

Version numbers track the plugin/marketplace release (`.claude-plugin/plugin.json`). Bump the
version in `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, AND
`gemini-extension.json` (Gemini CLI extension gallery reads it; keep it matching the release
tag) on every release so plugin users receive updates; attach freshly built `dist/` ZIPs to
each GitHub release.

## v2.5.0 — December 2026

- **Account guardrails in `weekly-content-batch` 2.5.0**, checked at kickoff per network: a daily
  cap that only goes up when posts earn it and the user agrees, never above 3; stop after 3 posts
  in a row under 20 views; a short pause when a week stays under the view floor; about 4 in 5
  posts in the format that works; one change at a time against a control.
- **No more copies.** Twins used to be the same video with another hook, one minute apart. A twin
  is now a different video or it isn't made, and a trial reel is only for a new video. Replaces
  the v2.2.0 routing. A copy check in step 6 stops the rest.
- **`review-performance` 2.1.0** checks first whether the account is being shown, compares with the
  account's own median, keeps trials apart, names where a reel loses people before suggesting a
  fix, and may end on "no change".
- **`hook-writer` 1.2.0:** plain titles pass the Restate test when the account's own numbers back
  them, and scoring rejects weak hooks instead of picking winners.
- `instagram-growth` and `tiktok-growth` diagnose near-zero views as "not being shown", instead of
  a hook or volume problem. `experimentation-and-ab-testing` asks for about 10 of each version
  instead of 3 to 5 pairs.
- **Ideas adapted, in our own words, from MIT-licensed collections:** earning volume in stages and
  the 1-in-5 test share from
  [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills); own-median
  comparisons and the hook-scoring test from
  [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill);
  keeping trials out of the baseline from
  [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills); fault before
  fix from
  [Akshat-Agrawal18/brand-builder-plugin](https://github.com/Akshat-Agrawal18/brand-builder-plugin);
  Instagram's list of reels it shows less from
  [manifoldmcp/marketing-skills](https://github.com/manifoldmcp/marketing-skills).

## v2.4.0 — December 2026

- **Brand and weekly upload folders.** Media uploaded for Metricool now goes in
  `<delivery folder>/<brand>/<YYYY-MM-DD_to_YYYY-MM-DD>/` (for example
  `<brand>/2026-12-14_to_2026-12-20`), never loose: one folder per brand, week folders inside. A weekly batch makes one folder for its batch
  window; a one-off post uses the folder covering its publish date. Batch notifications list
  old folders that are past their range so they can be cleaned up (Claude doesn't delete them
  unless asked). `schedule-on-metricool` 2.2.0, `weekly-content-batch` 2.4.0,
  `scheduling-and-queue` 2.0.1.

## v2.3.1 — December 2026

- Reviewed weekly batches now auto-publish everything, including posts due within 24 hours: the
  user's "good" at the hook checkpoint is the review. The 24-hour draft rule now applies only
  to one-off hand-made scheduling requests.

## v2.3.0 — December 2026

- **`hook-writer` 1.1.0: idea-first hooks.** Idea, payoff and hook are kept apart: the payoff is
  locked before any hook is written. Five fail tests knock out weak hooks: **Restate** (the
  hook is just the idea's title), **Leak** (the hook gives the payoff away), **Who** (the pain
  isn't specific to this audience; adding a label doesn't pass), **Receipt** (the pain isn't
  backed by a real signal) and **Save** (the payoff has nothing worth screenshotting). Weak
  hooks are rewritten on a new angle, at most 2 rounds. Rankings are framed as best guesses.
  The user's "good"/"weak" verdicts are saved to a hook bank in memory and read first. New
  worked example and evals.
- **`weekly-content-batch`: batch modes.** By default the run stops once at a **hook
  checkpoint**: one four-line card per piece (idea, on-screen hook, payoff, visual hook); the
  user answers good or weak; weak pieces are rewritten; no pass, no ship, no cutoff. New
  `references/hook-checkpoint.md`. **Fully automated** (the old unattended behavior) and
  **twins** (main + twin reel pairs) are now opt-in.
- "Scheduled (unattended) runs" are now "fully automated runs" across AGENTS.md,
  `schedule-on-metricool`, `scheduling-and-queue` and the Metricool guide.
- Pointers in `reels-script`, `short-form-video-script`, `idea-generation-and-ideation`,
  `audience-research` and `review-performance`.

## v2.2.0 — December 2026

- **Trial Reel gate** in `weekly-content-batch` and `schedule-on-metricool`. Metricool doesn't
  check whether an account can post Trial Reels, so an ineligible account just fails at publish
  time. Kickoff now reads the Instagram follower count (Metricool analytics first, then the
  profile) and saves it to memory as `instagram_followers` with a date and source. Twins go out
  as `TRIAL_REEL` at the profile's `trial_reel_min_followers` (default 200) or above. Below it,
  or with no count, the twin goes to Instagram as a normal `REEL`.
  New evals cover both skills.

## v2.1.0 — December 2026

- **Sweep:** every skill and tool guide now routes through Metricool. About 1,600 WoopSocial
  mentions across ~100 skills and 18 tool guides replaced, including the API-specific ones:
  TikTok (`tiktokData`: privacyOption, disable* toggles, commercial-content flags, `isAigc`),
  Instagram (`instagramData.type`), YouTube (`youtubeData`, thumbnails on verified channels),
  Pinterest (`boardId`), Threads, and thread chains via `descendants`.
- `platform-specs-and-validation` rewritten around Metricool's per-network data objects; Metricool
  has no dry-run validate, so the CHECK list runs before the create call. New
  `references/metricool-publish-spec.md` replaces the WoopSocial spec.
- Every "delete + recreate" is now "fix in place with updateScheduledPost; never delete";
  `crisis-and-moderation` pauses the queue by moving posts or setting them to draft.
- Best-time and analytics claims updated: Metricool returns analytics and a best-time model
  (labelled as its model).
- Validator check 9/9 now covers the whole repo: no WoopSocial outside the alternate-bridge
  pointers, no delete + recreate, no confirm-before-schedule.

## v2.0.0 — December 2026 (blakwerk fork)

- Forked and renamed to **skillz** (author blakwerk). MIT; the original copyright line stays.
- **Metricool is the default bridge:** new `tools/integrations/metricool.md`; WoopSocial kept as
  an alternate. `scheduling-and-queue` and `analytics-and-reporting` rebuilt around it.
- **New ground truths:** auto-publish (the request is the approval; 24-hour draft rule for hand-made requests only;
  scheduled runs auto-publish everything), never
  delete, brand facts in project memory.
- **Three process skills:** `weekly-content-batch` (mixed formats, reel pairs, always through
  Sunday, never blocks on a question), `schedule-on-metricool`, `review-performance`.
- Craft skills on the weekly path (`hook-writer`, `carousel-writer`, `caption-writer`,
  `reels-script`, `batch-content-plan`, `brand-profile`, `voice-builder`) read and write project
  memory. New `weekly-short-form` pack.
- Not yet swept: ~95 other skills still mention WoopSocial in passing (next release).

## v1.0.1 — July 2026

- **Fixed: 70 of 106 skill descriptions exceeded the Agent Skills spec's 1024-character limit**,
  causing claude.ai's skill uploader to reject them ("field 'description' in SKILL.md must be at
  most 1024 characters"). All 106 descriptions are now ≤1000 characters; every skill's trigger
  phrases and sibling routing were preserved (the cut material duplicated content already in
  each skill's body). Added a validator check (`scripts/validate-skills.sh`, check 5/8) so this
  can't regress silently again.
- Rebuilt all 106 skill ZIPs and 17 packs against the compressed descriptions.

## v1.0.0 — July 2026

Initial public release.

- **106 skills across 14 topics** — strategy & foundation, ideas & content angles, copy &
  captions, video scripts, AI video, visual & design, voice & music, editing & clipping,
  platform growth (all 9 platforms), planning & publishing, hashtags & SEO, community,
  influencer & monetization, analytics & optimization.
- Every skill: `SKILL.md` + 3–5 reference files + evals. All facts editorially reviewed and
  web-verified July 2026.
- **19 tool integration guides** (`tools/integrations/`) + registry.
- **17 topic packs** (`scripts/packs.json`) with per-skill ZIPs for claude.ai web upload;
  referenced tool guides are embedded into each skill ZIP at build time.
- Installable via `npx skills add`, Claude Code plugin marketplace, direct copy, ZIP upload
  (claude.ai), OpenClaw, and Hermes.
