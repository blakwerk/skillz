# Metricool publish spec — per-network fields

*Source of truth: the Metricool tool descriptions (`createScheduledPost`, `updateScheduledPost`)
and `tools/integrations/metricool.md`. Re-verify quarterly; fields change.*

## Networks (`providers[].network`)
`instagram · facebook · tiktok · youtube · linkedin · pinterest · threads · bluesky · twitter (X)
· gmb (Google Business Profile)`. One post carries one text + media set and one data object per
provider listed (empty `{}` if nothing to set).

## Per-network data objects
| Network | Required | Notable |
|---|---|---|
| **Instagram** `instagramData` | media; `type` (POST / REEL / TRIAL_REEL / STORY, default POST) | `isAiGenerated` (one flag per post), `collaborators`, `carouselTags`, `showReelOnFeed`, `audioConfiguration` (REEL/TRIAL_REEL on Business accounts linked to a Facebook Page) |
| **Facebook** `facebookData` | `type` (POST / REEL / STORY); REEL needs video | `title` (video only) |
| **TikTok** `tiktokData` | media (image or video) | `privacyOption`, `title`, `disableComment` / `disableDuet` / `disableStitch`, `commercialContentOwnBrand` / `commercialContentThirdParty`, `autoAddMusic`, `photoCoverIndex`, `isAigc` (video only) |
| **YouTube** `youtubeData` | video, `title`, `madeForKids` | `type` (video / short), `privacy`, `category`, `tags`, `isAiGeneratedContent`, `notifySubscribers` |
| **Pinterest** `pinterestData` | image (or video), `boardId` (numeric id or exact board name) | `pinTitle`, `pinLink`, `isAiGenerated`, `isAiGeneratedPerson` |
| **LinkedIn** `linkedinData` | text | `type` (post / poll), `documentTitle`, `publishImagesAsPDF` |
| **Threads** `threadsData` | text | `allowedCountryCodes` |
| **Bluesky** `blueskyData` | text ≤300 chars | `postLanguages` |
| **X** `twitterData` | text | one post only, never split; length limit depends on the account's X plan |

## Media rules
- Media are public URLs (Drive, Dropbox, export links); Metricool copies the file.
- **Instagram:** POST needs an image or carousel; REEL and TRIAL_REEL need a video; STORY image or
  video. Caption optional.
- **YouTube** needs a video. **Pinterest** needs an image (or video) and a board.
- **Custom video cover:** `videoThumbnailUrl` (jpg/png) or `videoCoverMilliseconds`, only for IG
  Reels/Trial Reels, TikTok (Business accounts), YouTube (verified channels), LinkedIn, Facebook
  Post/Reel. Elsewhere the whole request is rejected, so omit it.
- **Threads of posts:** `descendants` carries the following posts of a thread where the network
  supports it; check the tool description. X text is never split by the agent.

## Lifecycle facts
- **Delivery:** `autoPublish: true` publishes at the time; `false` pushes to the Metricool app for
  a manual post; `draft: true` saves unscheduled.
- **Dates** can't be in the past; `publicationDate` uses the brand's IANA time zone.
- **Fix:** `updateScheduledPost` replaces the whole post (send the full original `info`); the id
  changes, the uuid stays. **Never delete.**
- The response includes a `plannerUrl` and the post id.
