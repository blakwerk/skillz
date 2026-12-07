---
name: weekly-content-batch
description: >-
  Use on batch day to plan, make, check and schedule a full week of short-form content for one
  account, end to end through Metricool: reels (shipped as main + twin pairs), carousels and
  single-image posts. Run when the user says "batch day," "run the weekly batch," "plan and
  schedule this week," "make next week's content," or starts the weekly routine. This is the
  PROCESS spine: it runs a small team of roles (with an independent Critic and Compliance) and
  calls the craft skills at named steps — review-performance,
  content-pillars, idea-generation-and-ideation, hook-writer, reels-script, carousel-writer,
  caption-writer, platform-specs-and-validation, schedule-on-metricool. Account facts (brand,
  voice, CTAs, Metricool blogId, slots, delivery folder) come from project memory. Auto-publishes
  in Metricool and never deletes. For planning a period without producing it use
  batch-content-plan; for one-off scheduling use scheduling-and-queue.
metadata:
  version: 2.1.0
license: MIT
---

# Weekly content batch

Plan, make, check and schedule a week of short-form content, then tell the user what went out.
This skill is the **process**. The craft (how to write a hook, a carousel, a caption) lives in
the skills it calls at each step; don't re-derive that craft here.

## Step 0 — Load the account

Account facts live in the project's memory profile, never in this skill: brand, positioning,
voice and voice id, CTAs, Metricool `blogId`, time zone, posting slots, networks, formats in
rotation, licensed music, delivery folder, the "Human intervention" thread, and the performance
notes. Load them first. For a missing field, make a best guess, log it as an assumption and
carry on (see "Never block on a question"). If there is no profile yet, run `brand-profile`
(and `voice-builder` if samples exist) from what you can find, and save the result to memory.

If the user says the process changed somewhere else (for example a Notion page), read it and
follow it where it differs.

## The batch window: always through Sunday

The batch always covers content **up to and including the Sunday that ends the window**,
because that is when the Claude credits reset.

- **End:** the first Sunday at least 6 days after the run day. A Saturday run ends on the
  Sunday 8 days later; a Monday run ends on the Sunday 6 days later; a Sunday run ends on the
  next Sunday.
- **Start:** the first day after the last day already covered in Metricool, or the run day if
  nothing is scheduled. So a Saturday run that starts tomorrow covers Sunday through Sunday
  (8 days, both Sundays included).
- Fill every free slot in that window; never stop short of the end Sunday.
- Slots inside the next 24 hours: see the Timing rule below.

## Never block on a question

This skill runs unattended (a scheduled task early on Sunday), and the user reviews when they
can. A question must never hold up the batch.

- **Critical question** (it affects everything, for example a missing CTA or slot time): make
  the best guess from memory, last week's batch and the profile, log it as an assumption in
  `week-plan.md`, and carry on.
- **Question that blocks one format or one post** (for example no b-roll for a reel, a
  credit spend above the auto-approve line, a design asset missing): skip or draft only that
  piece. Make and schedule everything else. Save what's needed to finish the blocked piece in
  the week folder.
- **Never wait for an answer mid-run.** Collect every question and assumption, and put them in
  the final notification under "Needs you", each with what was done meanwhile and what
  happens if the user answers differently.
- Hard limits still apply: a legal or compliance fail is a kill or a rewrite, never a guess.
  Spending credits beyond the auto-approve line is never guessed; that piece waits.

## Global rules

- **Legal is a hard fail.** No income or results claims. No fake testimonials. No undisclosed
  affiliates. No music, footage or wording we lack rights to. Platform AI labels on where
  required.
- **Never delete anything in Metricool.** Flag it in the "Human intervention" thread instead,
  with title, date and time, auto-publish on or off, deadline and planner link.
- **Captions:** plain ASCII plus standard emoji (check the bytes). No hashtags unless there is
  evidence they help this account.
- **CTA comes from the profile** (for example a KIT signup or "link in bio"). Rotate between the
  profile's CTAs across the week; don't default to "save and follow".
- **9:16 safe zone** for vertical video: nothing under the right-side buttons; bottom band stays
  dark. Carousels are 1080x1350.
- **Never use another creator's wording verbatim.** Ideas can be borrowed; wording is ours.
- **Generation credits:** ElevenLabs voiceover for the weekly batch is auto-approved while the
  balance is above 50,000 credits. Any other spend needs the user's yes: hold only the pieces
  that need it (see "Never block on a question"). Never post a reel without music unless the
  user approves; a reel without licensed music waits as a draft.
- **Never reveal anything private** in posts, video or visuals.
- **Timing:** when the batch runs as a **scheduled task** (unattended, for example early
  Sunday), everything is scheduled with auto-publish on, including posts due within 24 hours.
  When the user starts the batch by hand, anything due within 24 hours goes in as a Metricool
  draft and the notification lists those first.
- **Footage:** b-roll comes from the clip library named in the profile. If a reel needs b-roll
  that doesn't exist there, swap the idea for one the library covers, or hold that reel and
  list the missing clips under "Needs you".
- **Honest numbers:** follow `review-performance`'s rules; never invent a metric.

## Roles

Work the run as a small team, one role at a time in step order. Makers never approve their own
work. Full role cards, with the craft skills each role uses: `references/roles.md`.

| Role | Owns | Uses |
|---|---|---|
| Head of Content | Steps 1 and 8, final calls, pillar balance, value vs promo mix | `content-pillars`, `social-strategy` |
| Growth Analyst | Step 2 | `review-performance`, `analytics-and-reporting` |
| Research Analyst + Idea Strategist | Step 3 | `idea-generation-and-ideation`, `trend-jacking`, `viral-reverse-engineering`, `competitor-analysis` |
| Copywriter | Step 4 | `hook-writer`, `reels-script`, `carousel-writer`, `caption-writer` |
| Critic (independent) | Step 4 review | `hook-writer` scoring rubric |
| Video Editor + Designer | Step 5 | `ai-voiceover`, `design-and-templates`, `canva` |
| Compliance (independent) | Step 6 | `platform-specs-and-validation`, the legal rules above |
| Publisher | Step 7 | `schedule-on-metricool` |

The Head of Content logs every Critic overrule in the week plan and never overrules Compliance.

## Formats and pairs

Each free slot gets a format: **reel**, **carousel** or **single image**, per the profile's
rotation. Only reels ship as a **main + twin** pair. Routing per network:
`references/formats-and-pairs.md`.

## Steps

1. **Kickoff (Head of Content).**
   - Load the profile and performance notes (Step 0).
   - Work out the batch window (start date through the end Sunday).
   - `getScheduledPosts` for the window plus one week. Never double-book a slot the user
     filled.
   - **Trial Reel gate:** read the Instagram follower count (Metricool analytics first, then
     the profile) and save it with today's date to the profile in memory. Twins go to
     Instagram as `TRIAL_REEL` at the profile's threshold or above (default 200), and as a
     normal `REEL` below it.
     Detail: `references/formats-and-pairs.md`.
   - List the free slots in the window and assign a format to each. Make a week folder in the project files,
     named by the week's Monday date.
2. **Review last week (Growth Analyst).** Run `review-performance`. Put its REVIEW block and the
   one thing to lean into at the top of `week-plan.md`. Save new findings to performance memory.
3. **Ideas (Research Analyst, Idea Strategist).**
   - Check the week's pillar balance and value vs promo mix with `content-pillars`.
   - Demand signals: vidIQ outliers or keywords, competitor top posts and unanswered comment
     questions (`competitor-analysis`), our own winners to recycle (at most 1 recycled post a
     week, via `content-recycling`).
   - Top accounts at two sizes: big accounts show topics; accounts under 10K show format and
     hooks. Note what repeats (`viral-reverse-engineering`). Never copy wording.
   - Trends from the last 2 weeks, ranked by follower potential (`trend-jacking`).
   - Label each idea **REFINE** (a tracked variation of a winner) or **EXPLORE** (new
     territory). Default mix 60/40.
   - Pick topics for the free slots. Check the POSTED record so nothing repeats.
4. **Script (Copywriter, then Critic).**
   - Per post, a brief: topic, format, pillar, REFINE/EXPLORE, the one takeaway, CTA.
   - **Hooks:** with `hook-writer`, write 10 hooks across 5 mechanisms. For a reel, pick a main
     and a twin of different mechanisms; for a carousel, the cover; for a single image, the
     first line.
   - **Body:** reels with `reels-script` (shot, on-screen text, spoken line, b-roll, music cue);
     carousels with `carousel-writer` (slide-by-slide); captions with `caption-writer`.
   - **Critic:** one independent pass (a fresh agent that sees only the drafts and the rules,
     never the maker's reasoning). It scores hooks with `hook-writer`'s rubric, gives pass/fail
     and a hype score (1-5). Advice only, except legal fails. Apply fixes; log overrules.
   - Save everything as `posts.json` in the week folder (schema: `references/posts-json.md`).
   - Caption shape: `{hook line}\n\n{body}\n\n{question or CTA}`. A twin changes only line 1.
5. **Produce (Video Editor, Designer).**
   - **Voiceover:** ElevenLabs, the profile's voice, one take per reel from the reels-script
     spoken lines. Download from the generation's preview URL.
   - **Video:** ffmpeg + PIL, reusing last week's build scripts from the project files. Hook
     on screen from frame 1 for about 6 s. Captions timed to the voice (silence detection plus
     text-length alignment, not just the largest gaps). Licensed music about 20 dB under the
     voice. Render main and twin.
   - **Carousels and images:** 1080x1350, built with `design-and-templates` or `canva`. Vary
     the design; don't reuse one template all week.
6. **Check (Compliance).**
   - Probe every video: 1080x1920, audio present, sane loudness. Images at spec
     (`platform-specs-and-validation`).
   - Contact-sheet opening frames (main and twin) and a mid frame; every carousel slide. Fix
     text overflow and safe-zone issues before scheduling.
   - Caption bytes are clean; no hashtags unless allowed.
   - Compliance outcome per piece: pass, rewrite or kill. Nobody overrules it.
   - **AI labels:** realistic AI voiceover, photorealistic AI video or AI-sung vocals need the
     label on Instagram, Facebook and Threads (and the TikTok/YouTube flags where they apply).
     A missing label is a hard fail.
7. **Schedule (Publisher).** Run `schedule-on-metricool` with the routing in
   `references/formats-and-pairs.md`. Test one post, then the rest. Record every post id.
8. **Notify and log (Head of Content).**
   - One message to the user: outcome and the window covered (start date through end Sunday),
     what went where, what was checked, anything left as a draft, a **"Needs you"** list
     (questions, assumptions made, pieces held), the planner link and the week-plan file.
   - Append the schedule table (date, slot, format, hooks, post ids) to `week-plan.md`.
   - Add the batch and its post ids to performance memory.

## Track per post

Hook mechanism, pillar, lane (REFINE/EXPLORE), format, CTA, pair id and which twin won (24 h and
7 days). `review-performance` reads this next week.

## References

- `references/roles.md` — role cards and the skills each role calls.
- `references/formats-and-pairs.md` — formats, the pair rule and per-network routing.
- `references/posts-json.md` — the week's `posts.json` schema.
- `tools/integrations/metricool.md` — the bridge contract.
