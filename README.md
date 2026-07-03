# linkedin-growth-advisor

A Claude skill for comprehensive LinkedIn profile analysis, content strategy, and post rewriting.

## What it does

**Audit mode** — Extracts and scores your last N LinkedIn posts using the 2026 LinkedIn algorithm
framework. Identifies patterns in what performs vs. what doesn't, with specific, data-driven recommendations.

**Strategy mode** — Generates a 1-month content calendar that directly addresses your audit gaps.
Each post idea includes a full hook (first line), format, CTC, and reasoning.

**Rewrite mode** — Takes your draft posts and rewrites them with stronger hooks, better structure,
and algorithm-optimized CTAs, while preserving your voice.

## Key features

- Live LinkedIn data extraction via Chrome MCP (physical scrolling, virtual DOM aware)
- 4-layer 100-point post scoring framework (Hook, Structure, Algorithm Signals, Voice)
- 2026 LinkedIn algorithm knowledge (150B-parameter model, signal hierarchy, format benchmarks)
- Viral content pattern library (6 hook archetypes, CTC templates, carousel best practices)
- Broad-appeal content strategy beyond niche topics

## Skill structure

```
linkedin-growth-advisor/
├── SKILL.md                          # Main skill entry point
└── references/
    ├── algorithm_2026.md             # LinkedIn 2026 algorithm deep reference
    ├── scoring_framework.md          # 4-layer 100-point audit framework
    ├── viral_patterns.md             # Viral hook archetypes and CTC templates
    ├── extraction_guide.md           # Chrome MCP extraction steps + JS script
    └── strategy_template.md          # 1-month content calendar template
```

## Usage

Trigger phrases:
- "Analyze my LinkedIn at [URL], last 30 posts"
- "Create a 1-month LinkedIn strategy for my AI consulting content"
- "Rewrite this LinkedIn draft: [paste post]"
- "Why aren't my LinkedIn posts getting traction?"

## Research basis

Built from:
- Justin Welsh (472.9M impressions) content patterns
- Jasmin Alić (#1 globally, Favikon rankings) hook framework
- Richard van der Blom 1.8M-post 2026 LinkedIn study
- LinkedIn arXiv paper 2501.16450 (150B-parameter ranking model)
- 360Brew algorithm analysis
- Live audit of 51 posts from an active LinkedIn creator

## Installation

Save `linkedin-growth-advisor.skill` to Claude's Skills settings, or copy the directory
into your Claude skills folder.
