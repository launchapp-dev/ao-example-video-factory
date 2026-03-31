# YouTube Content Factory — Agent Context

## What This Repo Is

A YouTube content production pipeline built on AO. Five agents collaborate to produce production-ready video briefs from trend research through SEO optimization.

## Data Layout

```
config/channel.yaml          — Channel niche, audience, content pillars (user edits this)
config/competitors.yaml      — Competitor channels to monitor
data/learnings.json          — Performance learnings from past videos (grows over time)
templates/                   — Script templates, thumbnail layout templates
scripts/                     — Utility scripts for data processing
output/                      — Production-ready video briefs and SEO packages
```

## Models in Use

- **claude-opus-4-6** — scriptwriter (creative writing quality matters most)
- **claude-sonnet-4-6** — content-planner, creative-director
- **claude-haiku-4-5** — trend-analyst, seo-specialist (speed for research/optimization)

## Rules for Agents

1. Always read config/channel.yaml to understand the channel's niche and audience
2. Check data/learnings.json for past performance patterns before making recommendations
3. Scripts must include a hook in the first 30 seconds — this is non-negotiable for YouTube
4. Thumbnail concepts must be high-contrast, readable at small sizes, and emotionally compelling
5. SEO metadata must be optimized for both search and browse (suggested/recommended) discovery
