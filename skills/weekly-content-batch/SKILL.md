---
name: weekly-content-batch
description: >-
  Use on batch day to plan, make, check and schedule a full week of short-form content for one
  account, end to end through Metricool: reels, carousels and single images. By default the user
  approves each piece on a short hook card before production; "fully automated" and "twins"
  are opt-in. Run when the user says "batch day," "run the weekly batch," "plan and
  schedule this week," "make next week's content," or starts the weekly routine. This is the
  PROCESS spine: it runs a small team of roles (with an independent Critic and Compliance) and
  calls the craft skills at named steps — review-performance,
  content-pillars, idea-generation-and-ideation, hook-writer, reels-script, carousel-writer,
  caption-writer, platform-specs-and-validation, schedule-on-metricool. Account facts (brand,
  voice, CTAs, blogId, slots) come from project memory. Auto-publishes in Metricool and never
  deletes. For planning a period without producing it use
  batch-content-plan; for one-off scheduling use scheduling-and-queue.
metadata:
  version: 2.5.0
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

## Batch modes: set at kickoff

Two switches, both **off unless the user asks for them** when starting the batch. Record both
at the top of `week-plan.md`.

| Switch | Off (default) | On (only when the user says so) |
|---|---|---|
| **Fully automated** | **Reviewed:** the run stops once at the hook checkpoint (step 4) and nothing ships until the user passes it. | No checkpoint: best-guess every question, carry on, list everything under "Needs you" (see "Never block on a question"). |
| **Twins** | One reel per slot, one hook. | A reel idea may also get a second, **different** video on another day. Never the same video with a new hook (`references/formats-and-pairs.md`). |

The hook craft is the same in both modes: `hook-writer`'s payoff-first method and its five fail
tests run on every piece, and the Critic re-runs them. Only the human gate differs.

## The batch window: always through Sunday

The batch always covers content **up to and including the Sunday that ends the window**,
because that is when the Claude credits reset.

- **End:** the first Sunday at least 6 days after the run day. A Saturday run ends on the
  Sunday 8 days later; a Monday run ends on the Sunday 6 days later; a Sunday run ends on the
  next Sunday.
- **Start:** the first day after the last day already covered in Metricool, or the run day if
  nothing is scheduled. So a Saturday run that starts tomorrow covers Sunday through Sunday
  (8 days, both Sundays included).
- Fill the free slots in that window up to the account's **daily cap** (next section); never
  stop short of the end Sunday. A slot above the cap stays empty.
- Slots inside the next 24 hours: see the Timing rule below.

## Account guardrails: checked at kickoff, per network

These come before filling slots, in both modes. The numbers are cautious defaults, not platform
rules; the profile can override each one, and the week plan says when it did.

- **Daily cap: volume is earned.** One post a day per network, trials and carousels included,
  until at least 7 of the last 10 posts there reached the view floor (100 views, or the
  profile's `view_floor`). Then propose one more a day in the final message; the user decides.
  Hold each step for two weeks. Never above 3 a day, at least 3 hours apart. The profile's
  `max_posts_per_day` wins if set. Never take the pace from a bigger account.
- **Stop at silence.** If the last 3 posts on a network, each at least 48 hours old, are all
  under 20 views, schedule nothing new there. Put it under "Needs you" with what to check:
  Account Status in the app, AI labels on the posts and the profile, near-copies, a recent jump
  in volume. Resume when the user says so. The other networks carry on.
- **Stuck below the floor.** If every post of the last 7 days on a network is under the floor
  but not silent, leave a gap of 2 to 3 days and change one thing before posting there again.
  More of the same isn't a fix.
- **Keep what works.** While a format keeps reaching the account's usual views or better, about
  4 in 5 posts stay in it unchanged (same topic type, hook style, length and audio) and about
  1 in 5 tests something new. This replaces the 60/40 mix in step 3 for that network.
- **Never the same reel twice.** Every reel is its own video. A new hook, title, caption or
  crop on the same video is still a copy, as a trial too.
- **One change at a time.** Per network, change only one of topic, hook style, format, length,
  audio or volume. Write it in the week plan as `testing: <what> against <control>`, with what
  counts as a win, before anything is scheduled. If the user asks for several changes at once,
  do them on at most half the posts, keep the other half as the control, and say so.

## Never block on a question

Outside the hook checkpoint, a question must never hold up the batch. In **fully automated**
mode this is absolute. In **reviewed** mode, put any open questions under the review cards so
the user can answer them in the same reply; still make a best guess for each, so the answer
only changes what it needs to.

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
- **Timing:** in both modes everything is scheduled with auto-publish on, including posts
  due within 24 hours. In reviewed mode the user's "good" at the checkpoint is the review the
  24-hour draft rule exists for.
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
| Critic (independent) | Step 4 review | `hook-writer` fail tests and rubric |
| The user (reviewed mode) | Step 4 hook checkpoint | the review cards (`references/hook-checkpoint.md`) |
| Video Editor + Designer | Step 5 | `ai-voiceover`, `design-and-templates`, `canva` |
| Compliance (independent) | Step 6 | `platform-specs-and-validation`, the legal rules above |
| Publisher | Step 7 | `schedule-on-metricool` |

The Head of Content logs every Critic overrule in the week plan and never overrules Compliance.

## Formats and pairs

Each free slot gets a format: **reel**, **carousel** or **single image**, per the profile's
rotation. With twins on, a reel idea may get a second, different video. Routing per network:
`references/formats-and-pairs.md`.

## Steps

1. **Kickoff (Head of Content).**
   - Load the profile and performance notes (Step 0).
   - Work out the batch window (start date through the end Sunday).
   - `getScheduledPosts` for the window plus one week. Never double-book a slot the user
     filled.
   - Set the **batch modes** (fully automated, twins) from the user's request; both off unless
     asked.
   - **Trial Reel gate** (only when a trial is planned): read the Instagram follower count (Metricool
     analytics first, then the profile) and save it with today's date to the profile in memory.
     It decides whether a new video may go out as a `TRIAL_REEL`. It never makes a copy safe.
     Detail: `references/formats-and-pairs.md`.
   - Run the **account guardrails** per network: daily cap, stop at silence, what stays
     unchanged, the one change being tested. Record all four at the top of `week-plan.md`.
   - List the free slots in the window, up to the cap, and assign a format to each. Make a week folder in the project files,
     named by the week's Monday date.
   - Make the batch's **upload folder**: inside the brand's folder in the delivery folder
     (`<delivery folder>/<brand>/`), a week folder named by the batch window as
     `YYYY-MM-DD_to_YYYY-MM-DD` (for example `2026-12-14_to_2026-12-20`). Every file uploaded
     for Metricool this week goes there (`schedule-on-metricool`).
2. **Review last week (Growth Analyst).** Run `review-performance`. Put its REVIEW block and the
   one thing to lean into at the top of `week-plan.md`. Save new findings to performance memory.
3. **Ideas (Research Analyst, Idea Strategist).**
   - Check the week's pillar balance and value vs promo mix with `content-pillars`.
   - Demand signals: vidIQ outliers or keywords, competitor top posts and unanswered comment
     questions (`competitor-analysis`), our own winners to recycle (at most 1 recycled post a
     week, via `content-recycling`).
   - Top accounts at two sizes: big accounts show topics; accounts under 10K show format and
     hooks. Note what repeats (`viral-reverse-engineering`). Never copy wording, and never copy a
     tactic or a posting volume without evidence that it worked for an account this size.
   - Trends from the last 2 weeks, ranked by follower potential (`trend-jacking`).
   - Label each idea **REFINE** (a tracked variation of a winner) or **EXPLORE** (new
     territory). Default mix 60/40; about 80/20 on a network where a format is winning (account
     guardrails).
   - Pick topics for the free slots. Check the POSTED record so nothing repeats.
4. **Hooks, review, then script (Copywriter, Critic, the user).**
   - Per post, a brief: topic, format, pillar, REFINE/EXPLORE, the **idea** (one sentence or
     fragment), the **payoff** (the specific thing the viewer walks away with), CTA.
   - **Hooks:** with `hook-writer` in idea-first mode: payoff locked first, 10 hooks across 5
     mechanisms, the five fail tests (Restate, Leak, Who, Receipt, Save), at most 2 rewrite
     rounds. Each hook comes with a **visual hook** (frame one for a reel, the cover for a
     carousel or image). Pick one hook per piece. A twin gets its own hook, script and
     opening shot.
   - **Critic** (before the user sees anything): re-runs the fail tests and the rubric
     independently. A fail goes back to the Copywriter for a rewrite.
   - **Hook checkpoint** (reviewed mode; skipped when fully automated): send the user one
     card per piece and stop until every piece has a verdict. Card format, reply handling and
     the hook bank: `references/hook-checkpoint.md`. **No pass, no ship**: a piece without a
     "good" is never produced or scheduled, and there is no cutoff.
   - Only passed pieces continue below.
   - **Body:** reels with `reels-script` (shot, on-screen text, spoken line, b-roll, music cue);
     carousels with `carousel-writer` (slide-by-slide); captions with `caption-writer`.
   - **Critic (script pass):** one independent pass (a fresh agent that sees only the drafts
     and the rules, never the maker's reasoning). It checks the body pays off the approved
     hook, gives pass/fail and a hype score (1-5). Advice only, except legal fails. Apply
     fixes; log overrules. Never change an approved hook without sending it back to the user.
   - Save everything as `posts.json` in the week folder (schema: `references/posts-json.md`).
   - Caption shape: `{hook line}\n\n{body}\n\n{question or CTA}`. A twin gets its
     own caption.
5. **Produce (Video Editor, Designer).**
   - **Voiceover:** ElevenLabs, the profile's voice, one take per reel from the reels-script
     spoken lines. Download from the generation's preview URL.
   - **Video:** ffmpeg + PIL, reusing last week's build scripts from the project files. Hook
     on screen from frame 1 for about 6 s. Captions timed to the voice (silence detection plus
     text-length alignment, not just the largest gaps). Licensed music about 20 dB under the
     voice. Render each reel once; a twin is a separate build with its own footage and voiceover.
   - **Carousels and images:** 1080x1350, built with `design-and-templates` or `canva`. Vary
     the design; don't reuse one template all week.
6. **Check (Compliance).**
   - Probe every video: 1080x1920, audio present, sane loudness. Images at spec
     (`platform-specs-and-validation`).
   - Contact-sheet opening frames (and the twin's, when twins are on) and a mid frame; every
     carousel slide. Fix text overflow and safe-zone issues before scheduling.
   - **Copy check:** compare each reel with the week's others and the POSTED record. The same
     video, script or voiceover under a new hook is a **kill**, whatever the post type. Reusing
     single b-roll clips is fine.
   - **Mostly text on Instagram:** Instagram says it shows reels that are mostly text less. If a
     reel is only text cards, add footage or a person, or make it a carousel. Skip this when the
     account's own numbers show its text reels doing well.
   - Caption bytes are clean; no hashtags unless allowed.
   - Compliance outcome per piece: pass, rewrite or kill. Nobody overrules it.
   - **AI labels:** realistic AI voiceover, photorealistic AI video or AI-sung vocals need the
     label on Instagram, Facebook and Threads (and the TikTok/YouTube flags where they apply).
     A missing label is a hard fail.
7. **Schedule (Publisher).** Run `schedule-on-metricool` with the routing in
   `references/formats-and-pairs.md`. Test one post, then the rest. Record every post id.
   Locally built media goes in this batch's upload folder, never loose in the delivery or brand folder.
8. **Notify and log (Head of Content).**
   - One message to the user: outcome and the window covered (start date through end Sunday),
     what went where, what was checked, any step of this process that was skipped and why,
     the guardrails that held something back, anything left as a draft, a **"Needs you"** list
     (questions, assumptions made, pieces held), the planner link and the week-plan file.
   - Name the upload folder used, and list this brand's older week folders that are past their range
     and can be cleaned up.
   - Append the schedule table (date, slot, format, hooks, post ids) to `week-plan.md`.
   - Add the batch and its post ids to performance memory.

## Track per post

Hook mechanism, pillar, lane (REFINE/EXPLORE), format, CTA, the fail-test results and rubric
score, how many review rounds it took (reviewed mode), whether it went out as a trial, and with
twins on the pair id. `review-performance` reads this next week; after about 4 weeks,
check whether the rubric scores predict the winners and say so in the review.

## References

- `references/hook-checkpoint.md` — the review card, reply handling, the hook bank.

- `references/roles.md` — role cards and the skills each role calls.
- `references/formats-and-pairs.md` — formats, the pair rule and per-network routing.
- `references/posts-json.md` — the week's `posts.json` schema.
- `tools/integrations/metricool.md` — the bridge contract.
