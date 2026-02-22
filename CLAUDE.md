# Project Memory

## Project Type
Crypto content production workspace — multi-agent content ecosystem powered by Claude Code.

## Agent Pipeline

### Step 1: Research (5 agents in parallel)
| Agent | Model | maxTurns | Job |
|-------|-------|----------|-----|
| **price-tracker** | Haiku | 3 | BTC, ETH, SOL prices from CoinGecko/CMC |
| **trend-tracker** | Haiku | 3 | Trending tokens from CoinGecko |
| **news-tracker** | Haiku | 3 | Headlines from CoinDesk, The Block, Decrypt |
| **sentiment-tracker** | Haiku | 3 | Fear & Greed Index, market mood |
| **onchain-tracker** | Haiku | 3 | DeFi TVL, whale activity, on-chain data |

### Step 2: Write + Review (7 parallel pairs)
| Writer | Model | Reviewer | Model |
|--------|-------|----------|-------|
| **x-writer** | Haiku | **content-reviewer** | Haiku |
| **reddit-writer** | Sonnet | **content-reviewer** | Haiku |
| **binance-writer** | Sonnet | **content-reviewer** | Haiku |
| **cmc-writer** | Haiku | **content-reviewer** | Haiku |
| **instagram-caption-writer** | Haiku | **content-reviewer** | Haiku |
| **instagram-image-writer** | Haiku | **content-reviewer** | Haiku |
| **instagram-carousel-writer** | Sonnet | **content-reviewer** | Haiku |

## Optimization Rules
- Each researcher: MAX 1-2 web searches, maxTurns: 3
- Each writer: read data, write draft, done — 2-3 tool calls max
- Reviews: parallel (one per post), never serial
- No scheduler — removed as unnecessary
- Always minimize token usage

## Skills
- **skill-creator** — Guide for building new custom skills

## Workspace Structure
```
.claude/agents/     → 13 agents (5 researchers, 7 writers, 1 reviewer)
.claude/skills/     → skill-creator
drafts/             → Output folder (data files + post drafts)
```

## Workflow
```
Research (5 parallel) → Write + Review (7 parallel) → Done
```
- Research data saved to `drafts/data-*.md`
- Post drafts saved to `drafts/[platform]-*.md`
