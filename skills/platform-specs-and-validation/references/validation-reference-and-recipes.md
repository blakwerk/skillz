# Error reference + two worked examples

## The check-then-create loop
```
1. getBrandSettings -> blogId, time zone, networks
2. Build info: text, media (public URLs), providers, publicationDate, <network>Data per provider
3. Run the CHECK list (no dry-run exists)
4. createScheduledPost for ONE post -> read the response (id, plannerUrl, or the error)
5. Fix the input on error (same input = same error); then the rest
6. Wrong after scheduling -> updateScheduledPost with the full info; never delete
```

## Common rejections → fix
| Symptom | Cause | Fix |
|---|---|---|
| Instagram post rejected | no media, or REEL without a video | add the image/video; REEL/TRIAL_REEL need video |
| YouTube rejected | missing video, `title` or `madeForKids` | add them; title ≤100 chars |
| Pinterest rejected | no image or no board | add an image and `boardId` (numeric id or exact name) |
| `VIDEO_THUMBNAIL_NOT_APPLICABLE` | cover sent where it doesn't apply | omit `videoThumbnailUrl` / `videoCoverMilliseconds` |
| Bluesky error | text over 300 characters | shorten; don't resend unchanged |
| X text too long | account's X plan limit | relay the error; let the person shorten it |
| `audioConfiguration` rejected | not a Business account linked to a Page, or no single catalogue match | pick the exact track id from the candidates, or have a human add audio in-app |
| Date error | time in the past | pick a future time in the brand's zone |

## Worked example 1 — fan-out Instagram + Facebook + Pinterest
```
NETWORKS: instagram, facebook, pinterest (one brand). One 1000x1500 image.
instagramData {type: POST}; facebookData {type: POST}; pinterestData {boardId: "<id>", pinTitle, pinLink}.
CREATE -> ok. (If Pinterest rejects: board name ambiguous -> pass the numeric board id.)
```

## Worked example 2 — TikTok + YouTube video with AI voiceover
```
tiktokData {privacyOption: PUBLIC_TO_EVERYONE, title: <hook>, isAigc: true}
youtubeData {type: short, title: <hook>, privacy: public, madeForKids: false, isAiGeneratedContent: false}
instagramData {type: REEL, isAiGenerated: true}
isAiGeneratedContent stays false: AI voice over real footage is not realistic synthetic people/events.
```

Both: every data object complete; media rules satisfied; declarations truthful; one test create
first; fixes in place; nothing deleted; metrics never fabricated.
