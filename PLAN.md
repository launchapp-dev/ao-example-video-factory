# YouTube Content Factory Pipeline — Build Plan

## Overview

An autonomous video content production pipeline that takes a channel niche and audience, researches trending topics, writes optimized scripts, generates thumbnail concepts and B-roll shot lists, produces SEO metadata packages, manages a content calendar, and reviews post-publish analytics to refine future content.

This example demonstrates AO as a **media production factory** — a content team replacement that runs on autopilot. It shows scheduled workflows (weekly content planning, daily analytics), multi-model routing (fast research vs deep creative writing), complex phase routing with rework loops, and structured output contracts.

## Data Flow

```
config/channel.yaml (channel niche, audience, brand voice)
    → trend-analyst agent (research-trends phase)
        → data/trend-report.json
            → content-strategist agent (plan-content phase)
                → data/content-calendar.json
                    → scriptwriter agent (write-script phase)
                        → output/script.md + output/b-roll-shotlist.md
                            → creative-director agent (creative-review phase) — DECISION
                                │
                                ├─ rework → scriptwriter (revise using feedback)
                                └─ advance → thumbnail-designer agent (design-thumbnails phase)
                                                → output/thumbnail-concepts.md
                                                    → seo-specialist agent (optimize-seo phase)
                                                        → output/seo-package.yaml
                                                            → output/final-brief.md (publish-ready)
```

### Post-Publish Analytics (scheduled, separate workflow)

```
data/analytics-sample.json (simulated YouTube Studio data)
    → scripts/fetch-analytics.sh (simulate API pull)
        → data/analytics-raw.json
            → analytics-reviewer agent (review-analytics phase)
                → output/analytics-report.md
                    → data/learnings.json (fed back into next content cycle)
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **trend-analyst** | `claude-haiku-4-5` | Fast scanning of trends, competitor topics, keyword research |
| **content-strategist** | `claude-sonnet-4-6` | Plans content calendar, picks topics, sequences uploads |
| **scriptwriter** | `claude-opus-4-6` | Writes engaging video scripts with hooks, pacing, CTAs |
| **creative-director** | `claude-sonnet-4-6` | Reviews scripts for quality, brand voice, engagement potential; verdicts: advance/rework |
| **thumbnail-designer** | `claude-haiku-4-5` | Generates thumbnail concepts with composition, text overlay, color psychology |
| **seo-specialist** | `claude-sonnet-4-6` | Optimizes title, description, tags, timestamps, end screens |
| **analytics-reviewer** | `claude-sonnet-4-6` | Analyzes post-publish performance, extracts learnings for future content |

**Models used:** 3 different models — haiku for fast scanning tasks, sonnet for analytical/review tasks, opus for deep creative writing.

## Phases

### Content Production Pipeline (`produce-video`)

#### 1. `research-trends` (agent: trend-analyst)
- Reads `config/channel.yaml` for niche, audience, and content pillars
- Reads `data/learnings.json` (if exists) for past performance insights
- Uses fetch MCP to research trending topics in the niche
- Analyzes competitor channels (from `config/competitors.yaml`)
- Identifies keyword opportunities, trending formats, content gaps
- Output: `data/trend-report.json` — ranked topic ideas with search volume signals, competition level, trend direction

#### 2. `plan-content` (agent: content-strategist)
- Reads trend report + channel config + existing content calendar
- Selects best topic based on: trend momentum, audience fit, content gap, production feasibility
- Plans video structure: format (tutorial, listicle, essay, reaction), target length, tone
- Assigns upload slot on content calendar
- Uses sequential-thinking MCP for structured topic evaluation
- Output: `data/content-calendar.json` (updated), `data/content-brief.json` (selected topic brief)

#### 3. `write-script` (agent: scriptwriter)
- Reads content brief + `config/channel.yaml` (brand voice) + `templates/script-template.md`
- Writes complete video script with:
  - Hook (first 30 seconds — critical for retention)
  - Structured sections with transitions
  - B-roll callouts inline (e.g., `[B-ROLL: screen recording of dashboard]`)
  - Audience engagement prompts (subscribe, comment, like)
  - End screen CTA
- Generates companion B-roll shot list with timestamps
- Output: `output/script.md`, `output/b-roll-shotlist.md`

#### 4. `creative-review` (agent: creative-director) — DECISION PHASE
- Reads script + content brief + `config/quality-criteria.yaml`
- Uses sequential-thinking MCP for structured evaluation
- Evaluates against criteria:
  - Hook strength (would YOU stop scrolling?)
  - Pacing and structure (no dead spots, clear progression)
  - Brand voice consistency
  - Audience engagement potential (comment-worthy moments)
  - Factual accuracy of claims
  - B-roll feasibility
- Verdict: `advance` (script is production-ready) or `rework` (with specific feedback)
- On rework: writes `output/review-feedback.md` with line-by-line notes
- Max 3 rework attempts before advancing anyway
- Output: `data/creative-review.json` with verdict, scores, feedback

#### 5. `design-thumbnails` (agent: thumbnail-designer)
- Reads approved script + content brief + `config/thumbnail-guidelines.yaml`
- Generates 3 thumbnail concepts, each with:
  - Composition description (layout, focal point, rule of thirds)
  - Text overlay (max 4 words, font style, placement)
  - Color palette (high contrast, platform-optimized)
  - Emotion/expression guidance (if featuring a person)
  - A/B testing rationale (why each variant might win)
- References `templates/thumbnail-styles.md` for channel-consistent aesthetics
- Output: `output/thumbnail-concepts.md`

#### 6. `optimize-seo` (agent: seo-specialist)
- Reads script + content brief + trend report + `config/channel.yaml`
- Uses fetch MCP to check current YouTube search suggestions
- Generates complete SEO metadata package:
  - Title (60 chars max, keyword-front-loaded, curiosity/value)
  - Description (first 2 lines above fold, timestamps, links, hashtags)
  - Tags (30 tags: primary keyword, long-tail, related topics, common misspellings)
  - Category and default language
  - Suggested timestamps/chapters
  - End screen and card placement recommendations
  - Hashtags (3 max, above-fold)
- Compiles final production brief combining all outputs
- Output: `output/seo-package.yaml`, `output/final-brief.md`

### Analytics Review Pipeline (`review-analytics`)

#### 1. `fetch-analytics` (command phase)
- Runs `scripts/fetch-analytics.sh` to simulate pulling YouTube Studio data
- Sources from `data/analytics-sample.json` (seeded realistic data)
- Extracts: views, watch time, CTR, retention curve, traffic sources, demographics
- Output: `data/analytics-raw.json`

#### 2. `analyze-performance` (agent: analytics-reviewer)
- Reads analytics data + the original content brief and SEO package
- Analyzes:
  - CTR vs title/thumbnail (which concept would have won?)
  - Retention curve vs script structure (where did viewers drop off?)
  - Traffic sources (search vs suggested vs external — SEO effectiveness)
  - Audience demographics vs target audience alignment
  - Comment sentiment themes
- Compares against channel benchmarks in `config/benchmarks.yaml`
- Extracts actionable learnings for future content
- Output: `output/analytics-report.md`, `data/learnings.json` (appended)

## Workflow Routing

### `produce-video` (default workflow)
```yaml
phases:
  - research-trends
  - plan-content
  - write-script
  - creative-review:
      on_verdict:
        rework:
          target: write-script    # scriptwriter revises using creative director feedback
      max_rework_attempts: 3
  - design-thumbnails
  - optimize-seo
```

### `review-analytics` (scheduled workflow)
```yaml
phases:
  - fetch-analytics
  - analyze-performance
```

## Schedules

| Schedule | Cron | Workflow | Purpose |
|---|---|---|---|
| `weekly-content-production` | `0 9 * * 1` | `produce-video` | Monday 9 AM — produce next week's content |
| `daily-analytics-review` | `0 18 * * *` | `review-analytics` | Daily 6 PM — review yesterday's performance |

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Read/write all content files, scripts, configs |
| **fetch** | `@modelcontextprotocol/server-fetch` | Research trending topics, check YouTube search suggestions |
| **sequential-thinking** | `@modelcontextprotocol/server-sequential-thinking` | Structured evaluation in content planning and creative review |
| **memory** | `@modelcontextprotocol/server-memory` | Persistent knowledge graph of past content, audience insights, what works |

## Config Files

| File | Purpose |
|---|---|
| `config/channel.yaml` | Channel niche, audience demographics, brand voice, content pillars |
| `config/competitors.yaml` | Competitor channels to monitor for trends and gaps |
| `config/quality-criteria.yaml` | Scoring rubric for creative review (hook, pacing, voice, engagement) |
| `config/thumbnail-guidelines.yaml` | Channel thumbnail style guide (colors, fonts, composition rules) |
| `config/benchmarks.yaml` | Channel performance benchmarks (avg CTR, retention, views) |

## Templates

| File | Purpose |
|---|---|
| `templates/script-template.md` | Video script structure template with section markers |
| `templates/thumbnail-styles.md` | Reference thumbnail styles that work for this channel |
| `templates/seo-checklist.md` | SEO optimization checklist for titles and descriptions |

## Sample Data

| File | Purpose |
|---|---|
| `data/analytics-sample.json` | Simulated YouTube Studio analytics data for past videos |
| `data/learnings.json` | Accumulated learnings from analytics reviews (grows over time) |

## Key AO Features Demonstrated

1. **Multi-model routing** — haiku for fast scanning, sonnet for analysis/review, opus for creative writing
2. **Scheduled workflows** — weekly content production + daily analytics review
3. **Phase routing with rework** — creative director can send scripts back for revision
4. **Decision contracts** — structured verdicts from creative review
5. **Output contracts** — structured SEO packages, content briefs, analytics reports
6. **Data feedback loops** — analytics learnings feed into next content cycle
7. **Command phases** — shell scripts for data fetching/simulation
8. **Multi-agent pipeline** — 7 specialized agents forming a complete content team
