# Content types, publish config + two worked examples

## Swipeable content-type menu (pick by niche + goal)
| Type | Why it completes | Goal it serves |
|---|---|---|
| Listicle ("7 X that…") | each item = one swipe; strong save impulse | saves, reach |
| Before / after | the reveal pulls swipes; deeply shareable | shares, reach |
| Step tutorial | one step per slide mirrors how people follow | saves, follows |
| Hot take / unpopular opinion | splits the room → comments | comments, reach |
| Photo / aesthetic dump | native, low-friction, visual | reach, brand affinity |
| Story arc ("how I went from X→Y") | narrative tension to the payoff | follows, comments |
| Myth vs fact | disagreement drives shares/comments | comments, shares |

## Slide blueprint (5–7 slides)
```
Slide 1  HOOK: visual + overlay (question/claim) + payoff promise
Slide 2  set up the problem / first item (one idea)
Slide 3-5 progressive reveal, one idea each, cliffhanger to the next
Last     REWARD (best insight/punchline) + ONE CTA (save/comment/follow); deliver the promise
Caption  question + context; 1-2 hashtags; overlay keywords mirror search terms (TikTok SEO)
```

## Metricool PHOTO publish-config block (required fields)
```
a TikTok photo post (images in `media`, `tiktokData`)
privacyOption: PUBLIC_TO_EVERYONE | SELF_ONLY | MUTUAL_FOLLOW_FRIENDS | FOLLOWER_OF_CREATOR
disableComment: false            # comments are the engagement engine on TikTok
autoAddMusic: true            # APPLIES to PHOTO - a track lifts distribution
commercialContentOwnBrand: <true if promoting your own brand>      # TikTok commercial-content disclosure
commercialContentThirdParty: <true if a third party paid/gifted> # paid-partnership disclosure - set TRUTHFULLY
autoPublish: autoPublish true         # or autoPublish false = send to Metricool app (push notification) for the creator to finish
disableDuet / disableStitch: required by the API contract but IGNORED for PHOTO (set either)
cover: NOT used for PHOTO (video-only)
```
Then run the **pre-publish checks** (the CHECK list in `platform-specs-and-validation`). **Edit = fix in place** with `updateScheduledPost` while it's scheduled; never delete. Media
specs + (public media URL; Metricool copies the file): see `tools/integrations/metricool.md`.

## Worked example 1 — listicle (blunt indie-founder voice)
```
ANGLE: "5 settings that fix slow Notion" (SaaS niche). SLIDE 1: "your Notion is slow. 4 of these are why."
2-5: one setting each, "the last one is the big one." LAST: the #1 fix + "save this / comment your load time."
PUBLISH: PHOTO, PUBLIC, disableComment (false) true, autoAddMusic true, commercialContentOwnBrand false, commercialContentThirdParty false, autoPublish true. 1 hashtag.
```

## Worked example 2 — before/after, paid partnership (warm studio voice)
```
ANGLE: "the receipts shoebox -> clean books in 3 steps" (bookkeeping). SLIDE 1: the messy before + "this took 20 min."
2-4: each step. LAST: the after + "save this for tax season." PAID by a software brand -> commercialContentThirdParty: TRUE (disclosed).
PUBLISH: PHOTO, PUBLIC, disableComment (false) true, autoAddMusic true, commercialContentOwnBrand false, commercialContentThirdParty TRUE. Validate -> publish.
```

Both: swipeable type matched to niche; hook + progressive reveal + reward/CTA for completion; 9:16
1080×1920; truthful disclosure flags; images made externally; Metricool publishes native PHOTO; metrics
from native analytics (never fabricated).
