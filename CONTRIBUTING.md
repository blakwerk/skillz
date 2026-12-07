# Contributing

Contributions are welcome — the two highest-value PRs are a **new tool integration** and a
**new skill**. Both have a house pattern; matching it is most of the review.

## The fastest useful PR: add a tool integration

1. Write `tools/integrations/<tool-name>.md` — the connection layer: how to connect/authenticate,
   what the API/tool actually offers, pricing/plan/licensing gotchas. Study
   [tools/integrations/kling.md](tools/integrations/kling.md) for the shape.
2. Add a row to [tools/REGISTRY.md](tools/REGISTRY.md) in the right cluster.
3. Volatile facts (pricing, tiers, legal terms) must be attributed and carry a
   **verify-quarterly** note — never state them as timeless.

## Adding a skill

Every skill is a directory under `skills/` with this exact structure:

```
skills/<skill-name>/
  SKILL.md              # frontmatter (name matches the directory) + the craft
  references/           # 3–5 deep-dive files the agent loads on demand
  evals/evals.json      # test cases
```

House rules the review will hold you to:

- **One skill = one job-to-be-done**, with explicit boundaries and routing to sibling skills.
  The frontmatter `description` is the trigger surface: write the phrases real users say, and
  route near-miss requests to the right sibling by name.
- **Every backticked `skill-name` mention must resolve** to a real directory under `skills/`.
- **Opinionated, current, honest.** Teach how top practitioners actually do the job now — not
  generic best-practice lists. No fabricated stats; attribute volatile figures and tag them
  verify-quarterly. No engagement-bait tactics, ever.
- **The bridge is Metricool by default** (WoopSocial is an alternate). Its capability surface is
  documented in [tools/integrations/metricool.md](tools/integrations/metricool.md) — don't
  contradict that guide. It publishes, schedules and reports analytics, and does not generate
  media. Measurement language: read Metricool analytics; native dashboards or GA4/UTM for what
  it doesn't return. Never fabricate a number.
- **Auto-publish, never delete.** The user's request is the approval; on a hand-made request, anything
  due within 24 hours goes in as a draft (scheduled runs auto-publish everything); nothing is deleted in the bridge. See the ground truths in
  [AGENTS.md](AGENTS.md).

## Before you open a PR

```bash
./scripts/validate-skills.sh
```

CI runs the same script; a red validator is an automatic revision request. If you add a skill
that belongs in a topic pack, add it to [scripts/packs.json](scripts/packs.json) too (the
validator checks pack integrity).

## Scope

This repo covers organic social media for AI agents. Out of scope: paid-ads campaign management,
platform-API client libraries, and anything requiring credentials to be committed. When in
doubt, open an issue first — happy to scope it with you.
