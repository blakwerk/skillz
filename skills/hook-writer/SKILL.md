---
name: hook-writer
description: >-
  Use to write the hook — the opening that earns attention — for any social content: a
  caption's first line, a video's first three seconds, a carousel cover slide, a thread opener,
  a YouTube title, or an email subject. Run when the user says "write a hook," "hook for this,"
  "opening line," "first three seconds," "cover slide," "make this scroll-stopping," "make it
  hookier," or when good content keeps getting ignored. Works from finished content OR from a
  bare idea (idea-first mode: idea → payoff → hook). Reads brand-profile, voice, the audience
  and the user's saved hook verdicts first, so hooks sound like the brand and hit a real pain,
  not viral-bait templates. Every hook must pass five fail tests (Restate, Leak, Who, Receipt,
  Save) and the weak ones get rewritten, not reworded. Hooks must be TRUE to the content that
  follows and never overpromise. For full captions use caption-writer; for full video scripts
  use the video skills. This writes the opening itself.
metadata:
  version: 1.3.0
license: MIT
---

# Hook Writer

The hook is the highest-leverage line in any piece of content. On a feed, attention is the
scarce resource and the hook is the only thing competing for it — if the opening fails,
nothing else you made gets seen. A great hook can carry mediocre content; a weak hook buries
great content.

Three ideas run through everything here:

1. **A hook works by opening a gap.** Curiosity, tension, stakes, dissonance, self-relevance —
   the hook creates something the reader *needs to resolve*, and the only way to resolve it is
   to keep going. Hooks are about the **mechanism**, not the template.
2. **A hook is a promise, and the content must pay it off.** A hook that overpromises wins the
   tap and loses the trust — and platforms punish the bounce that follows.
3. **Idea, payoff and hook are three different things.** The *idea* is what the piece is about.
   The *payoff* is the specific thing the viewer walks away with. The *hook* is the gap that
   makes them need the payoff. The two most common AI failures are a hook that just restates
   the idea, and a "hook" that is the whole idea in disguise. Keep the three apart.

## Step 0 — Read the foundation first

From project memory (fall back to `brand-profile.md`, `voice.md` and `audience.md` files only
if memory has none):

- **Brand profile and voice.** A hook in the wrong voice still fails; the fingerprint and
  "never" list apply to the opening line too.
- **The audience** (from `audience-research` or the profile): who they are, their real pains,
  their own words. The Who and Receipt tests below run against this, never against a
  stereotype of the niche.
- **The hook bank:** the user's saved verdicts on past hooks ("good" / "weak"). Read the weak
  ones as things not to repeat and the good ones as the bar to clear. If the user judges hooks
  in this session, append each verdict to the bank (see `references/scoring.md`).

If there's no profile, run `brand-profile` (and `voice-builder` if samples exist) first.

### When building a reusable hook library

Keep each hook usable on its own. Give it a short name, a concrete cue, the question or expectation it creates, and the payoff it requires. Use separate fields for delivery (Audio, Video, Text, Other) and the hypothesized mechanism (curiosity, surprise, recognition, proof, stakes, participation or unknown). Tag every contributing channel. Count matching subtitles once with the spoken line. Separate two cues when either still works alone. A plain script without production notes can leave delivery unspecified.

Try a visible result with its cause withheld, then a recognizable situation with the same payoff. For example, show a wet umbrella opening indoors, or say “My upstairs neighbor just watered my desk.” Both need a real reveal. Test muted, audio-only and together. Give viewers enough context to form a question. [Headline field experiments](https://www.nature.com/articles/s41598-024-81575-9) support testing specificity in context. Their outcome was clicks. Measure retention separately.

## Step 1 — Pin the format and its cutoff

A hook for a caption first line is not a hook for a video's first three seconds. Identify the
format and the constraint it imposes (see `references/formats.md`):

- **Caption** — one line before the "…more" cutoff (~125 chars on Instagram).
- **Video** — the first 1–3 seconds, across *three channels at once*: what's on screen, the
  first spoken words, and on-screen text. Must work muted; the **on-screen text hook and the
  visual hook** carry it.
- **Carousel cover** — slide 1 is the hook; it must promise the swipe.
- **Thread opener** — the first post must promise the thread's payoff.
- **YouTube** — title + thumbnail together.
- **Email** — subject + preview text, mobile-truncated.

## Step 2 — Lock the payoff before writing any hook

- **From finished content:** mine it for its strongest raw element — the most surprising fact,
  the highest stakes, the most specific number, the sharpest point of view, the most relatable
  moment. That element is the hook's raw material.
- **From a bare idea (idea-first mode):** there's nothing to mine yet, which is exactly when
  hooks collapse into restating the idea. So write the **payoff first**: one or two lines of
  the specific thing the viewer gets — named items, a script, a number, an example. Run the
  **Save test** on it (would someone screenshot this?). A vague payoff ("check your examples,"
  "focus on one benefit") gets sharpened before any hook is written.

Also name the **pain or desire** the piece speaks to, and run the **Receipt test**: can it be
traced to a real signal (an audience comment, a DM, a forum thread, a search query, the
language bank in memory)? If not, it's a hypothesis — say so, and never present it as fact.

## Step 3 — Generate many, across different mechanisms

Write **10 candidate hooks** across at least **5 mechanisms** from `references/mechanisms.md`
(curiosity gap, contrarian, stakes, specificity, identity, story, mistake, transformation,
question, timeliness, authority). Each is written as **the gap that leads to the locked
payoff**. No more than **2 candidates may share a sentence shape** (for example "Getting X but
no Y?") — variety is the point.

For video, each candidate is a pair: the **on-screen text hook** and a one-line **visual hook**
(what is on screen in frame one).

## Step 4 — Run the fail tests, then score

First the five **fail tests** (any fail knocks the candidate out; full wording and examples in
`references/scoring.md`):

| Test | Fails when… |
|---|---|
| **Restate** | the hook could serve as the idea's title — it names the topic instead of opening a gap |
| **Leak** | the hook gives away the answer, the list items or the instruction — a full idea in disguise. Promising a count ("3 fixes") is fine; naming the fixes is not |
| **Who** | the pain would land the same for anyone — not specific to this audience. Adding the audience's label is not a pass |
| **Receipt** | the pain or claim isn't traceable to a real signal (a hypothesis may ship only if labeled as one) |
| **Save** | the payoff behind the hook has nothing worth screenshotting |

**The account's own numbers beat these tests.** If plain titles ("10 ways to
reuse one photo") are among the account's best posts by watch time and views, a plain title passes
Restate for that account, and so does a mechanism the profile rules in. Say so next to the
test. A plain promise of what the viewer gets is not the same failure as a vague topic label.

**What scoring can and can't do.** It's good at throwing out weak hooks and poor at picking the
winner. One [public test](https://github.com/Jakeschincariol/instagram-agent-skill) on 74 real short-video hooks found a text score near a coin flip at telling
a creator's hits from their misses (AUC 0.56), and good at catching deliberately bad ones (0.83).
So use the tests to reject, not to rank, and let watch time decide.

Then score the survivors on the rubric (Gap, Specificity, Truth, Fit, Voice, Pull). Every test
and score quotes the exact words it judged — no bare numbers.

## Step 5 — Rewrite the weak ones (at most 2 rounds)

Any candidate that failed a test or scored low gets **rewritten, not reworded**: keep the
payoff, change the angle or the mechanism, and fix the named failure. Re-run the tests and
the rubric. Stop after 2 rounds; drop what still fails. Never pad the list back to 10 with
weaker lines.

## Step 6 — Pick, tune and confirm the payoff

Keep the best 1–2. Polish for the format (cut to the cutoff; for video, the on-screen text plus
the visual; carousel cover legible at a glance). Re-check voice. Confirm the content delivers
what the hook promises — if it doesn't, change the hook, not the truth.

## Deliver options, recommend one — honestly

Give the user the **top 2–3 hooks** on different mechanisms, each with its payoff (and visual
hook for video), and recommend one with a one-line reason tied to the goal. Call the pick what
it is: **a best guess from the rubric**. Real audience data outranks it — say how to test it
(taking turns between hook styles on different videos) rather than claiming certainty.

When a process skill asks for a **review card** (as `weekly-content-batch` does), deliver only
the four lines it asks for — idea, hook, payoff, visual hook — with no reasoning attached.

## Quality bar — self-check

- Is the **payoff locked and specific** before the hook was written (Save test)?
- Does every shipped hook pass **Restate, Leak, Who and Receipt**?
- Does the hook open a **gap** a stranger needs to close, **inside the format's cutoff**?
- Is it **true** — does the content pay it off without a bait-and-switch?
- Does it **sound like them**, and avoid everything the hook bank marked weak?
- Were the weak candidates **rewritten on a new angle**, not reworded?
- Is the recommendation framed as a **best guess** with a way to test it?

If it doesn't pass "would a stranger need the next beat?", it isn't a hook yet.

## Edge cases

- **Thin or vague content:** ask (or, unattended, decide and log) what the single most
  surprising / highest-stakes element is. Don't fabricate a hook the content can't support.
- **Nothing surprising in the content:** that's a content problem — say so, and sharpen the
  payoff or the post itself.
- **The creator isn't in the audience:** their sense of the audience's pains is a hypothesis
  until a signal backs it. Lean hardest on the Receipt test here; clichés about a group are the
  usual failure.
- **"Make it hookier":** run Step 5 on the named hooks — new angle, same payoff — and show the
  full list again.
- **Sensitive/regulated topics:** no fear-mongering, no overstated claims; respect the brand's
  compliance guardrails even in the opening line.
- **Tempted to overpromise for reach:** don't. A truthful hook the content delivers beats a
  viral-bait line that burns trust and bounces.

## Related skills

- `brand-profile`, `voice-builder`, `audience-research` — read first; supply voice, guardrails,
  and the real pains and language.
- `idea-generation-and-ideation` — where the idea comes from; this skill turns it into payoff +
  hook.
- `caption-writer` — uses this for the first line; this skill is the deep version.
- `reels-script`, `tiktok-script`, `short-form-video-script` — use this for the opening seconds
  and build the body around the locked payoff.
- `thread-writer` — uses this for the thread opener.
- `weekly-content-batch` — runs this per post and shows the review card.
- `experimentation-and-ab-testing` — test the top 2–3 hooks on a real audience; audience data
  outranks the rubric.

## References

- `references/mechanisms.md` — the hook mechanism taxonomy (why each one works).
- `references/formats.md` — hook craft by format and the cutoffs that govern each.
- `references/scoring.md` — the five fail tests, the rubric, the rewrite loop, the hook bank,
  anti-patterns.
- `references/examples.md` — content → many hooks → scored → chosen, plus an idea-first
  worked example with the failures the tests catch.
