# Toutiao Publisher Skill for OpenClaw

An OpenClaw SKILL that provides browser automation workflows for Toutiao (头条) content creators.

> **Note**: This skill is designed for **manual reference and educational purposes**. Automated publishing on Toutiao via browser automation may violate platform terms of service and result in account suspension. Use at your own risk.

## Overview

This skill documents the Toutiao creator backend (`mp.toutiao.com`) publishing workflows, including:
- Article graphic publishing
- Micro-headline (微头条) publishing strategies
- Platform configuration and best practices
- Data analytics navigation

## Prerequisites

- Active Toutiao creator account
- Browser access to `https://mp.toutiao.com/profile_v4/index`
- Logged-in session on the Toutiao creator platform

## Installation

Place the `SKILL.md` in your OpenClaw skills directory, or use the skill directly through the OpenClaw skill system.

### Standard OpenClaw Path
```
~/AppData/Roaming/LobsterAI/SKILLs/toutiao-publisher/SKILL.md
```

## Workflows

### 1. Article + Micro-Headline Publishing

Navigate to: `https://mp.toutiao.com/profile_v4/graphic/publish`

Steps:
1. Enter title (2-30 Chinese characters)
2. Enter content in the editor
3. Check "同时发布微头条" (Publish as micro-headline simultaneously)
4. Check "投放广告" (Ad monetization)
5. Check "头条首发" (First-publish bonus)
6. Click "预览并发布" (Preview & Publish)

> **Important**: Micro-headline standalone publishing has been removed from PC interface. Use method above or mobile app.

### 2. Creative Inspiration Topic Participation

1. Go to Toutiao creator homepage
2. Find "创作灵感" (Creative Inspiration) section
3. Click relevant topic hashtag
4. Participate in the discussion thread

### 3. Data Analytics

- Creator homepage: Fan count, total reads, cumulative earnings
- Per-content metrics: Impressions, reads, comments, likes
- Income overview: `https://mp.toutiao.com/profile_v4/analysis/income-overview`

## Content Guidelines

- **Micro-headline length**: 200-300 characters recommended
- **Structure**: 3-point format works best
- **Authenticity**: Avoid clickbait; maintain authentic voice
- **Exclusivity**: 72-hour exclusivity required for "First Publish" bonus
- **Disclaimers**: Add "Personal opinion only" or "For reference only" for health/medical content

## Architecture

This skill is a **documentation/reference skill** — it provides structured operational knowledge for browser automation contexts. It does not include executable code but rather serves as a workflow specification.

## Limitations & Risks

⚠️ **Critical**: Based on real-world testing (April 2026), automated publishing via browser extensions/plugins has resulted in account suspension on Toutiao (7-day ban observed). 

**Recommendations**:
- Use this skill for **data viewing and content planning only**
- **Manual publishing only** for actual content distribution
- Browser automation limited to read-only operations (analytics, research)

## License

MIT License — See [LICENSE](LICENSE) for details.

## Contributing

Pull requests welcome. For major changes, please open an issue first.

## Related

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [Toutiao Creator Platform](https://mp.toutiao.com)
