# Caption SEO, publish config + two worked examples

## Caption-SEO formula (first ~100 chars do the work)
```
[PRIMARY KEYWORD PHRASE - the actual topic] - [value-prop: what they get in one line].
[secondary keyword / dual-target] #nichehashtag #secondary
```
Example: "Beginner home workout no equipment - 15 min, no jumping, no gym. #homeworkout #noequipment".
Lead with the search phrase (not "this saved me"); mirror it in **on-screen text** + the first spoken line.

## Reach-settings defaults (and the brand-safety tradeoff)
| Field | Default for reach | Restrict when |
|---|---|---|
| disableComment (false) | ON (engagement engine) | active harassment / sensitive topic |
| disableDuet (false) | ON (free distribution) | brand-safety / legal / sensitive |
| disableStitch (false) | ON (free distribution) | brand-safety / legal / sensitive |
| privacyOption | PUBLIC_TO_EVERYONE | testing (SELF_ONLY) — not for branded |

## Metricool VIDEO publish-config block (required fields)
```
a TikTok video post (`tiktokData`)
privacyOption: per the account (PUBLIC_TO_EVERYONE for reach; branded can't be private)
disableComment: false            # engagement engine
disableDuet: false               # APPLIES to VIDEO - free distribution
disableStitch: false             # APPLIES to VIDEO - free distribution
cover: <image media>          # the video's cover/thumbnail -> the title-card look (1080x1920)
commercialContentOwnBrand: <true if promoting own products>        # disclosure - truthful
commercialContentThirdParty: <true if a third party paid>        # disclosure - truthful; #ad up front
autoPublish: autoPublish true         # or autoPublish false = inbox-to-finish (add a trending sound natively)
autoAddMusic: required by the API but IGNORED for VIDEO (it applies to PHOTO)
```
Then run the **pre-publish checks** (`platform-specs-and-validation`) — privacy, disclosure flags,
`MEDIA`, `CONTENT`. **Edit = fix in place** with `updateScheduledPost` while it's scheduled; never delete. Media specs +
(public media URL; Metricool copies the file): `tools/integrations/metricool.md`.

## autoPublish true vs autoPublish false
**autoPublish true** = publishes straight to TikTok (everything set via the API). **autoPublish false** = lands in
the creator's the Metricool app (push notification) to finish in-app — choose it when you want a **licensed trending sound** (the
API can't attach Commercial Music) or last-touch edits.

## Worked example 1 — educational, own brand (blunt indie-founder voice)
```
CAPTION: "Notion running slow? 5 settings that fix it - do #2 first. #notiontips #productivity"
CONFIG: VIDEO, PUBLIC, comment/duet/stitch ON, cover = "5 settings that fix slow Notion" title frame, commercialContentOwnBrand TRUE, commercialContentThirdParty false, autoPublish true. 1080x1920, ~45s. Validate -> schedule.
```

## Worked example 2 — paid partnership + trending sound (warm studio voice)
```
CAPTION: "Bookkeeping for freelancers - 3 steps before tax season. #ad #smallbusiness #bookkeeping"
CONFIG: VIDEO, PUBLIC, comment/duet/stitch ON, cover = step-1 title frame, commercialContentThirdParty TRUE (paid), commercialContentOwnBrand false. Wants the trending sound -> autoPublish autoPublish false (creator adds it in the inbox). Validate -> publish.
```

Both: keyword-led caption; reach settings open; title-card cover; truthful disclosure (#ad up front); specs
right; video file external; Metricool publishes a TikTok video post (`tiktokData`) + the `isAigc` AI label; metrics native (never fabricated).
