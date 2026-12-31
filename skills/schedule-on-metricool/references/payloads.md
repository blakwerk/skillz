# Payload examples

Values in `<>` come from project memory or the week's `posts.json`. Field names follow the
Metricool tool descriptions; re-check them there if a call is rejected.

## Reel (Instagram REEL + TikTok + YouTube Short)

```json
{
  "autoPublish": true,
  "draft": false,
  "publicationDate": {"dateTime": "2026-12-08T09:00:00", "timezone": "<tz>"},
  "text": "<caption>",
  "media": ["https://drive.google.com/file/d/<id>/view"],
  "providers": [{"network": "instagram"}, {"network": "tiktok"}, {"network": "youtube"}],
  "instagramData": {"type": "REEL", "isAiGenerated": <bool>},
  "tiktokData": {"privacyOption": "PUBLIC_TO_EVERYONE", "title": "<hook>", "isAigc": <bool>},
  "youtubeData": {"type": "short", "title": "<hook, <=100 chars>", "privacy": "public",
                  "category": "<profile category>", "madeForKids": false,
                  "isAiGeneratedContent": false}
}
```

## Trial reel (Instagram TRIAL_REEL)

Only for a new video, and only when the Trial Reel gate passes (see SKILL.md step 4). Never for
another version of a reel that is already posted or scheduled.

```json
{
  "autoPublish": true,
  "draft": false,
  "publicationDate": {"dateTime": "2026-12-10T09:00:00", "timezone": "<tz>"},
  "text": "<caption>",
  "media": ["https://drive.google.com/file/d/<id>/view"],
  "providers": [{"network": "instagram"}],
  "instagramData": {"type": "TRIAL_REEL", "isAiGenerated": <bool>}
}
```

## Carousel (Instagram POST with several images)

```json
{
  "autoPublish": true,
  "draft": false,
  "publicationDate": {"dateTime": "2026-12-09T12:00:00", "timezone": "<tz>"},
  "text": "<caption>",
  "media": ["<slide 1 url>", "<slide 2 url>", "<slide 3 url>"],
  "mediaAltText": ["<slide 1 alt>", "<slide 2 alt>", "<slide 3 alt>"],
  "providers": [{"network": "instagram"}],
  "instagramData": {"type": "POST", "isAiGenerated": <bool>}
}
```

## Single image

Same as the carousel with one item in `media`.

## Due within 24 hours

Same payload with `"draft": true`. Say so in the notification.
