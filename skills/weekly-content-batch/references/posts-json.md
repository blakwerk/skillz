# posts.json

One file per week folder. One object per post (a reel pair is one object with two hooks).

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
      "takeaway": "the one thing a viewer leaves with",
      "hooks": {
        "candidates": [{"text": "…", "mechanism": "curiosity", "score": 0}],
        "main": {"text": "…", "mechanism": "stakes"},
        "twin": {"text": "…", "mechanism": "specificity"}
      },
      "script": "reels-script output, or slide list for a carousel",
      "caption": {"main": "…", "twin_first_line": "…"},
      "cta": "kit | link-in-bio | comment | follow",
      "critic": {"pass": true, "hype": 2, "notes": "…", "overruled": false},
      "compliance": "pass",
      "ai_label": true,
      "media": {"main": "…mp4", "twin": "…mp4"},
      "metricool_ids": {"main": [], "twin": []}
    }
  ]
}
```

Fields for a carousel: `script` holds the slides; `hooks.main` is the cover; there is no twin.
