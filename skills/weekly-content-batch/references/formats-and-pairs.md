# Formats, pairs and routing

## Formats

The profile in memory says which formats are in rotation and roughly how many of each a week.
The Head of Content assigns one per free slot in step 1.

| Format | Spec | Craft skill | Instagram type |
|---|---|---|---|
| Reel | 1080x1920, 9:16 safe zone | `reels-script` | `REEL` (twin, when twins are on: `TRIAL_REEL` or `REEL`) |
| Carousel | 1080x1350, 2-20 slides | `carousel-writer` | `POST` with several images |
| Single image | 1080x1350 | `caption-writer` + `design-and-templates` | `POST` |

## The pair rule (reels only, twins on)

Twins are **off by default**: each reel ships once with one hook. Only when the user asks for
twins at kickoff:

- Every reel ships as a **main + twin**, scheduled 1 minute apart.
- The twin is the same video with a different on-screen hook (a different `hook-writer`
  mechanism) and a different caption first line. Nothing else changes, so the test is clean.
- In reviewed mode the user passes both hooks on the review card. The main is the hook that
  scored higher with the Critic. Pair results from
  `review-performance` feed next week's choice of mechanisms.
- Carousels and single images ship once, no twin.

## Routing per network

| Piece | Instagram | TikTok | YouTube |
|---|---|---|---|
| Reel (or main) | `REEL` | yes | `short` |
| Reel twin | `TRIAL_REEL` if the Trial Reel gate passes; otherwise a normal `REEL` | no (TikTok punishes duplicates) | `short` |
| Carousel | `POST` | photo post only if the profile says so | no |
| Single image | `POST` | no | no |

## Trial Reel gate (Instagram twins; twins on only)

Metricool doesn't check whether the account can post Trial Reels. If it can't, the post just
fails at publish time and the user gets a failure notice. So check before scheduling:

1. In kickoff, read the Instagram follower count. Use Metricool analytics first
   (`getAnalyticsAvailableMetrics` for the Instagram followers metric, then
   `getAnalyticsDataByMetrics` for the latest day). If that isn't available, use the count in
   the profile.
2. Save it to the profile in memory as `instagram_followers: <n> (as of <date>, <source>)`, so
   the next run and the user can see it.
3. The threshold is the profile's `trial_reel_min_followers` (default **200**).
   - At or above the threshold: the twin goes to Instagram as `TRIAL_REEL`.
   - Below it, or if the count is unknown: the twin goes to Instagram as a normal `REEL`,
     one minute after the main, like any other pair. It must differ from the main in its
     on-screen hook and caption line 1 (the pair rule), so it is a variant, not an identical
     repost, which Meta's originality rules penalise.
4. Put the gate result in the week plan and in the final message ("Trial Reels: on/off,
   <n> followers").

If a Trial Reel still fails, fix the scheduled post in place with `updateScheduledPost`
(change `instagramData.type` to `REEL`). Never delete it. Then lower confidence in the gate and log
it under "Needs you".

Other networks follow the profile's network list. Facebook and Threads posts need the same AI
labels as Instagram.
