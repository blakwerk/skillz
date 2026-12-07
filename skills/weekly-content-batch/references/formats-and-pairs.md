# Formats, pairs and routing

## Formats

The profile in memory says which formats are in rotation and roughly how many of each a week.
The Head of Content assigns one per free slot in step 1.

| Format | Spec | Craft skill | Instagram type |
|---|---|---|---|
| Reel | 1080x1920, 9:16 safe zone | `reels-script` | `REEL` (main), `TRIAL_REEL` (twin) |
| Carousel | 1080x1350, 2-20 slides | `carousel-writer` | `POST` with several images |
| Single image | 1080x1350 | `caption-writer` + `design-and-templates` | `POST` |

## The pair rule (reels only)

- Every reel ships as a **main + twin**, scheduled 1 minute apart.
- The twin is the same video with a different on-screen hook (a different `hook-writer`
  mechanism) and a different caption first line. Nothing else changes, so the test is clean.
- The main is the hook that scored higher with the Critic. Pair results from
  `review-performance` feed next week's choice of mechanisms.
- Carousels and single images ship once, no twin.

## Routing per network

| Piece | Instagram | TikTok | YouTube |
|---|---|---|---|
| Reel main | `REEL` | yes | `short` |
| Reel twin | `TRIAL_REEL` (once the account has more than 200 followers; before that, skip IG for the twin) | no (TikTok punishes duplicates) | `short` |
| Carousel | `POST` | photo post only if the profile says so | no |
| Single image | `POST` | no | no |

Other networks follow the profile's network list. Facebook and Threads posts need the same AI
labels as Instagram.
