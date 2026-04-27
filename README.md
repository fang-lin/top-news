# top-news

> Personalized top news briefing with trend insights and preference learning.

An agent skill that delivers personalized news briefings from free RSS feeds and public APIs. Supports multi-topic selection, scheduled delivery, streak tracking, trend analysis, and user feedback learning.

## Features

- **Personalized onboarding** — multi-turn setup with topic, source, format, schedule preferences
- **Free data sources** — RSS feeds + Hacker News API, no paid API required
- **Smart ranking** — recency + popularity + user interest scoring
- **Deduplication** — title similarity matching across sources
- **Streak tracking** — marks articles trending for multiple days (🔥)
- **Trend insights** — weekly analysis of persistent and emerging topics
- **Preference learning** — 👍/👎 feedback tracking over time
- **Scheduled delivery** — cron-based automatic briefing at user-chosen times
- **3 output formats** — headlines, summaries, deep analysis
- **i18n** — agent auto-translates to user's language at runtime
- **Locale sources** — auto-suggests local media based on user language (EN, ZH, DE)

## Requirements

- An AI agent with `code_execution`, `web`, `memory`, and `cronjob` toolsets
- Python 3.9+ (for scripts)
- No API keys required for basic operation (NewsAPI optional for expanded coverage)

## Installation

**Hermes Agent:**
```bash
hermes skills tap add fang-lin/top-news
hermes skills install top-news --force
```

**npx skills (Claude Code, Cursor, etc.):**
```bash
npx skills add fang-lin/top-news
```

**Manual:**
```bash
cp -r skills/top-news ~/.hermes/skills/
```

## Usage

Once installed, tell your agent:
- "Set up my news briefing"
- "Give me today's top news"
- "新闻快报" / "每日热点"

The agent will walk you through setup on first use, then deliver briefings on schedule.

## Data Sources

20+ verified free sources across 7 categories:

| Category | Sources |
|----------|---------|
| Technology | Hacker News, TechCrunch, The Verge, Ars Technica, 36氪 |
| AI/ML | Hacker News AI, MIT Tech Review |
| Finance | Bloomberg, FT Chinese |
| World | BBC News, AP News |
| Entertainment | Variety, 虎嗅 |
| German | Spiegel, tagesschau, Heise, FAZ, Golem, t3n |

Users can add custom RSS feeds during setup.

## How It Works

```
Cron trigger → Agent loads skill
  → fetch_news.py (RSS + API aggregation)
  → rank_and_dedup.py (scoring, dedup, streak tracking)
  → Agent composes briefing text + trend analysis
  → Delivers to user via messaging platform
  → Collects feedback, updates preferences
```

## License

MIT
