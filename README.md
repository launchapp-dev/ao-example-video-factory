# YouTube Content Factory Pipeline

End-to-end YouTube video production automation — from trend research and topic selection through script writing, creative review, thumbnail concepts, and SEO optimization.

## Workflow Diagram

```
[research-trends]            Scan trending topics, competitor content, keyword gaps
       │
       ▼
[plan-content]               Select topic, define angle, outline structure
       │
       ▼
[write-script]               Write full video script with hooks, segments, CTAs
       │
       ▼
[creative-review] ◄──────── Review script for engagement, pacing, brand fit
       │  rework → back to write-script (up to 3x)
       ▼
[design-thumbnails]          Generate thumbnail concepts and copy
       │
       ▼
[optimize-seo]               Title, description, tags, end screen strategy
```

### Analytics Workflow

```
[fetch-analytics]            Pull performance data for published videos
       │
       ▼
[analyze-performance]        Retention analysis, CTR, audience insights → learnings
```

## Quick Start

```bash
cd workflows/video-factory

# Configure your channel
vim config/channel.yaml
vim config/competitors.yaml

# Run video production pipeline
ao workflow run produce-video

# Review published video performance
ao workflow run review-analytics
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **trend-analyst** | claude-haiku-4-5 | Fast trend scanning, keyword research, competitor analysis |
| **content-planner** | claude-sonnet-4-6 | Topic selection, content strategy, outline structure |
| **scriptwriter** | claude-opus-4-6 | Script writing with hooks, pacing, audience engagement |
| **creative-director** | claude-sonnet-4-6 | Creative review, thumbnail concepts, visual direction |
| **seo-specialist** | claude-haiku-4-5 | Title/description/tag optimization, search strategy |

## Workflows

| ID | Description |
|---|---|
| `produce-video` | Full production pipeline: trends → SEO-ready brief |
| `review-analytics` | Post-publish performance analysis |

## AO Features Demonstrated

- Multi-agent pipeline with creative review rework loop (up to 3 iterations)
- Multi-model routing (fast scanning vs deep creative writing)
- Fetch MCP for trend research and analytics
- Scheduled workflows for content calendar cadence
- Output contracts (structured content briefs, SEO metadata packages)
- Feedback loop: analytics workflow feeds learnings back to trend research
