# BigName Insight

A Claude Code skill for deep personality, decision-style, and collaboration analysis of notable founders, investors, and executives.

## What it does

- Auto-triggers when you mention a person or paste interview content
- Produces structured profiles with quantified scores across 8 dimensions
- Saves all profiles to a single Obsidian file for cumulative comparison
- Supports both `/bigname-insight <name>` command and auto-detection

## Scoring Framework

**Four Core Traits** (each 1-10, averaged to trait score)

**Four Capability Dimensions**
- 执行力 (Execution)
- 战略力 (Strategic Thinking)  
- 沟通难度 (Communication Difficulty) — higher = harder
- 合作友好度 (Collaboration Friendliness) — higher = better

## Install

```bash
mkdir -p ~/.claude/skills/bigname-insight
cp SKILL.md ~/.claude/skills/bigname-insight/SKILL.md
```

## Usage

```
/bigname-insight 张一鸣
/bigname 黄峥
```

Or just paste an interview — Claude will auto-detect and trigger the analysis.

## Profiles included (samples)

See `samples/` for the three seed profiles used to build this skill:
- 高继扬 (Galaxea AI) — 工程理性主义者
- 曹旭东 (Momenta) — 终局思维者  
- 徐新 (今日资本) — 品类猎手型长期主义者
