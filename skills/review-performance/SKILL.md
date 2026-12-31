---
name: review-performance
description: >-
  Use to read how a short-form account's recent posts performed in Metricool (cross-checked in
  vidIQ), including which hook mechanism, pillar and format
  people stayed for, and turn it into one thing to lean into, or no change when the data is thin. Run on batch day (step 2
  of weekly-content-batch), for a mid-week read of pairs, or when the user asks "how did last
  week do," "which hooks won," or "what should we do more of." Leads with hold and skip rate,
  then saves and shares, then views. Never fabricates a number. For a full multi-platform
  report with KPIs mapped to goals use analytics-and-reporting; to design a test use
  experimentation-and-ab-testing.
metadata:
  version: 2.1.0
license: MIT
---

# Review performance

At small follower counts, view totals are mostly noise. The useful signals are:

- whether the account is being shown at all,
- how long people watch: average watch time together with the share staying past 3 seconds, and
- which hook mechanism, pillar, format, lane and hype level they stayed for.

## Inputs

- From project memory: Metricool `blogId`, time zone, funnel (if any), performance notes.
- The hook log for the period: `week-plan.md` and `posts.json` in the week folder (hooks,
  mechanisms, pillars, formats, pair ids, post ids).

## Steps

0. **Is it being shown?** Per network, look at the last 10 posts before anything else. If most
   are under 20 views, the account isn't being shown and nothing about hooks, formats or pillars
   can be read from them. Say that, list the checks (Account Status, AI labels, near-copies, a
   jump in volume), and skip the comparisons for that network.
1. `getBrandSettings` to confirm the brand and time zone.
2. `getAnalyticsAvailableMetrics`, then `getAnalyticsDataByMetrics` per network (Instagram,
   TikTok, YouTube, plus any in the profile) for the date range. Pull what the catalogue offers
   of: views, reach, average watch time, skip rate (share leaving in the first 3 seconds),
   saves, shares, follows, comments, profile visits and link clicks.
3. If the account is connected in vidIQ, cross-check retention and skip rate there.
4. Funnel, only if the profile has one (for example KIT signups from link in bio): count
   trigger-word comments and read link clicks. Don't wait on the user for anything no connector
   reads (signups, DMs, sales): mark it "not available", add it to the "Needs you" list, and
   carry on.
5. Join each post to its hook-log entry: mechanism, pillar, format, lane, hype score, CTA, pair
   id.
6. **Compare against the account itself.** Use its own median views and watch time over the last
   30 posts on that network, never a benchmark from elsewhere. Leave out posts under 48 hours
   old. Compare trial reels only with other trials, because followers don't see them.
7. Compare hook styles across different videos, at 7 days. Don't name a winner before about 10
   posts of each kind that were actually shown (100+ views each). Older batches may hold twin
   copies of one video: those often got very different views by luck, so don't read them as a
   hook test.
8. **Name the fault before the fix,** per post, against the account's own usual:

   | What the numbers show | Where it breaks | What to change |
   |---|---|---|
   | Few stay past 3 s, watch time short | the opening | hook and first frame, keep the body |
   | Many stay past 3 s, watch time short | the middle | cut length and dead spots, keep the hook |
   | Both good, few shares | nothing to pass on | a payoff worth sending |
   | Both good, few views | not the video | Account Status, copies, topic, volume |
9. Compare formats (reel vs carousel vs image) on the same signals, and note the CTA that drove
   the most funnel actions.
10. Profile check: compare the best posts of the last 14 days (by interactions, shares, saves
   and skip rate, not views alone) with the niche's top accounts and trends. Say plainly where
   the account matches the winners and where it doesn't.

For interpretation depth (mapping metrics to goals, platform-specific signals), use the METER
method in `analytics-and-reporting`.

## Output

A short REVIEW block for the top of the week plan:

- **Shown or not:** per network, how many of the last 10 posts passed 20 and 100 views.
- **Attention:** average watch time and hold together, against this account's own best posts of a
  similar length, and what the best and worst had in common. High hold with short watch time
  means the opening works and the video doesn't.
- **Hooks:** which hook style won, per platform, or "too early to tell" with the count so far.
- **Formats and pillars:** what held up, what didn't.
- **Funnel:** only if the account has one.
- **What changed since the last review**, next to what moved. If more than one thing changed,
  say the cause can't be told.
- End with **one** thing to lean into, or "no change: not enough data". Keeping things as they
  are is a valid result.

Save lasting findings to the project's performance memory. Template and an example:
`references/review-template.md`.

## Honest-numbers rules

These merge this skill's rules with `analytics-and-reporting`'s honest scope:

- Report numbers **exactly as read**, with the source. Label your own interpretation as
  interpretation.
- **Never fabricate, estimate as fact, inflate or cherry-pick.** A missing metric is a gap to
  flag, not a zero; zero is a recorded value.
- **Thin data:** don't change direction on fewer than about 10 posts of a kind. Say so when the
  data is thin. Single posts and short windows are noisy.
- **Correlation is not cause.** Say "posts with X did better", not "X made them do better",
  unless a test isolated it.
- **Show what underperformed**, not only wins.
- **Label every explanation** as shown by the data, likely, or a guess, and keep the ones that
  turned out wrong in the log, so they aren't reused.
- Lead with whether it was shown, then average watch time and hold, then saves and shares, then
  views.
- Keep an experiment log: every REFINE variation and EXPLORE test, what changed, and its result.
