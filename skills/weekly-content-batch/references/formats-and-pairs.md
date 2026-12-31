# Formats, pairs and routing

## Formats

The profile in memory says which formats are in rotation and roughly how many of each a week.
The Head of Content assigns one per free slot in step 1.

| Format | Spec | Craft skill | Instagram type |
|---|---|---|---|
| Reel | 1080x1920, 9:16 safe zone | `reels-script` | `REEL`, or `TRIAL_REEL` for a new idea being tested |
| Carousel | 1080x1350, 2-20 slides | `carousel-writer` | `POST` with several images |
| Single image | 1080x1350 | `caption-writer` + `design-and-templates` | `POST` |

## Twins: a second video, never a second copy (twins on only)

Twins are **off by default**: each reel idea ships once. When the user asks for twins, an idea may
get one more video, and it has to be a different video:

- **Different means** new footage or a new opening scene, its own voiceover and script, its own
  hook and its own caption. Test: put the two side by side with the text hidden. If a stranger
  would say it's the same video, it's a copy.
- **Not different enough:** a new on-screen hook, title, caption, cover, crop, speed or music on
  the same video.
- **If it can't be made different, don't make it.** Use the slot for another idea, or leave it
  empty.
- At least 3 days apart, and both count toward the daily cap.
- In reviewed mode the user passes the twin on its own card.
- Carousels and single images have no twin.

**Why.** Instagram lists reels that were already posted on Instagram among the ones it aims to
show less
([ranking explained](https://about.instagram.com/blog/announcements/instagram-ranking-explained)),
and its help page says a trial may get limited reach if the same content was shared before
([about trial reels](https://help.instagram.com/1013292530224018)). It doesn't publish how
similar is too similar, so stay well clear of the line. (verify-quarterly)

**To compare hooks,** don't re-post a video. Use hook style A and hook style B on different videos,
taking turns, about 10 of each, and read them with `review-performance`.

## Routing per network

| Piece | Instagram | TikTok | YouTube |
|---|---|---|---|
| Reel (or main) | `REEL` | yes | `short` |
| Reel twin (a different video) | `REEL`, or `TRIAL_REEL` if the gate passes | yes, as its own video | `short` |
| Carousel | `POST` | photo post only if the profile says so | no |
| Single image | `POST` | no | no |

## Trial Reel gate (Instagram)

A trial shows a **new** reel to people who don't follow the account first. It is not a way round
the copy rule, and it isn't open to every account. Metricool doesn't check, so an ineligible post
just fails at publish time. Before scheduling one:

1. Read the Instagram follower count in kickoff (Metricool analytics first, then the profile) and
   save it to the profile as `instagram_followers: <n> (as of <date>, <source>)`.
2. Instagram's help page asks for a public account that can be recommended, with at least 200
   followers on a professional account or 1,000 on a personal one (verify-quarterly). The
   profile's `trial_reel_min_followers` overrides that.
3. Below the line, or if the count is unknown: no trial. A new video can go out as a normal
   `REEL` within the daily cap; a copy goes nowhere.
4. Put the result in the week plan and the final message ("Trial Reels: on/off, <n> followers").
5. Trials count toward the daily cap. Judge them only against other trials, because followers
   don't see them.

If a trial fails, or the app warns that a reel is too similar, stop scheduling trials for that
account, log it under "Needs you", and leave the post as it is. Never delete it.

Other networks follow the profile's network list. Facebook and Threads posts need the same AI
labels as Instagram.
