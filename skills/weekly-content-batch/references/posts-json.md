# posts.json

One file per week folder. One object per post. A twin is a different video, so it is its own object.

```json
{
  "week": "2026-12-07",
  "posts": [
    {
      "id": "w49-01",
      "slot": "2026-12-08T09:00",
      "format": "reel",
      "pillar": "behind the scenes",
      "lane": "REFINE",
      "topic": "…",
      "idea": "one sentence or fragment",
      "payoff": "the specific thing a viewer leaves with",
      "pain_receipt": "link or quote, or \"hypothesis\"",
      "hooks": {
        "candidates": [{"text": "…", "mechanism": "curiosity", "tests": {"restate": true, "leak": true, "who": true, "receipt": true, "save": true}, "score": 0}],
        "main": {"text": "…", "mechanism": "stakes", "visual": "frame one, or the cover"},
        "twin_of": null
      },
      "review": {"mode": "reviewed", "rounds": 1, "verdict": "good"},
      "script": "reels-script output, or slide list for a carousel",
      "caption": {"main": "…"},
      "cta": "kit | link-in-bio | comment | follow",
      "critic": {"pass": true, "hype": 2, "notes": "…", "overruled": false},
      "compliance": "pass",
      "ai_label": true,
      "media": {"main": "…mp4"},
      "metricool_ids": {"main": []}
    }
  ]
}
```

- `hooks.twin_of` holds the `id` of the first video when this one is its twin, otherwise `null`.
- `review.mode` is "reviewed" or "fully automated"; `review.verdict` is `good`, or `null` while
  waiting. Only `good` pieces (or every piece in fully automated mode) get media and ids.
- Fields for a carousel: `script` holds the slides; `hooks.main` is the cover and
  `hooks.main.visual` describes it.
