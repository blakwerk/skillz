# The CHECK framework — make a post publish-ready on every network

Metricool has no dry-run validate call, and an error on the same input is final. CHECK gets
every network's data object right before `createScheduledPost`.

## C — Collect the networks + brand
- `getBrandSettings`: the brand's connected networks and time zone. One brand per post; never
  post one brand's content to another.

## H — Hydrate per-network fields
- Fill each provider's data object (see `metricool-publish-spec.md`): Instagram `type`; TikTok
  privacy and toggles; YouTube `title`, `type`, `privacy`, `madeForKids`; Pinterest `boardId`.
- Account values: Pinterest board by numeric id or exact name; TikTok privacy from the brand's
  rules (`PUBLIC_TO_EVERYONE` unless the person says otherwise).

## E — Enforce media + content rules
- Instagram REEL/TRIAL_REEL need video; POST needs an image; YouTube needs video; Pinterest needs
  an image and a board; Bluesky ≤300 characters; X stays one post.
- Where one content item can't fan out cleanly (a carousel to YouTube, a Pin that needs its own
  image), make separate posts.

## C — Confirm truthful declarations (human judgment)
- AI labels, TikTok commercial-content flags and YouTube `madeForKids` are **truthful
  declarations, not knobs**. Never flip them to clear an error; fix the real field.

## K — Knock it through
- Create one post and read the response. Then the rest. On an error, fix the input and resend
  only that post. A wrong scheduled post is fixed with `updateScheduledPost`, never deleted.

## The publish-readiness brief
```
BRAND: blogId + time zone (getBrandSettings); networks in the post
FIELDS: each provider's data object complete (type / privacy / board / title / madeForKids)
MEDIA/CONTENT: media rules satisfied; separate posts where fan-out conflicts; limits respected
DECLARATIONS: AI labels, commercial content, madeForKids truthful - never flipped to pass
CREATE: one test post -> read -> rest; fix in place with updateScheduledPost; never delete
```
