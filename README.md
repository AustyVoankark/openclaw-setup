# OpenClaw Setup — Austyn Bunting

Complete documentation of my OpenClaw configuration, skills, agents, and workflow.

## Overview

- **OpenClaw Version:** 2026.3.13 (61d171a)
- **Primary Model:** `deepseek/deepseek-chat`
- **Fallback Models:** GLM‑5, Gemini 2.5‑Flash, LM Studio (local)
- **Gateway:** `ws://127.0.0.1:18789` (loopback‑only)
- **Workspace:** `C:\Users\beast\.openclaw\workspace`
- **Agent Team:** Magnus (manager), Coder, Researcher

## Installation

OpenClaw is installed globally via npm:

```bash
npm install -g openclaw
```

The gateway runs as a Windows Scheduled Task on port 18789, bound to loopback only for security.

## Configuration

### Core Files

| File | Purpose |
|------|---------|
| `AGENTS.md` | Operating rules, security, autonomous mode |
| `SOUL.md` | Personality and communication style |
| `USER.md` | User profile, technical stack, active projects |
| `IDENTITY.md` | Agent identity (Magnus) |
| `MEMORY.md` | Long‑term memory (decisions, preferences, lessons) |
| `HEARTBEAT.md` | 30‑minute health checks and autonomous work queue |
| `BACKLOG.md` | Prioritized task queue |
| `LESSONS.md` | Self‑improvement learnings |

### Model Configuration

Primary model: **deepseek/deepseek‑chat**  
Fallbacks: **GLM‑5**, **Gemini 2.5‑Flash**, **LM Studio (local)**

Aliases configured for quick switching:
- `gemini` → `google/gemini‑2.5‑flash`
- `groq` → `groq/llama‑3.3‑70b‑versatile`
- `cerebras` → `cerebras/llama‑3.3‑70b`
- `codestral` → `mistral/codestral‑latest`
- `glm5` → `glm5/zai‑org/GLM‑5‑FP8`
- `kimi` → `together/moonshotai/Kimi‑K2.5`
- `nemotron` → `baseten/nvidia/Nemotron‑120B‑A12B`
- `deepseek‑r1` → `deepseek/deepseek‑reasoner`
- `lmstudio` → `lmstudio/local‑model`

### Agent Team

| Agent | Workspace | Primary Model | Fallbacks | Purpose |
|-------|-----------|---------------|-----------|---------|
| **main** | `C:\Users\beast\.openclaw\workspace` | `deepseek/deepseek‑chat` | – | Manager (Magnus), coordinates specialists |
| **coder** | `C:\Users\beast\.openclaw\agents\coder` | `mistral/codestral‑latest` | `deepseek/deepseek‑reasoner` | Coding, debugging, feature development |
| **researcher** | `C:\Users\beast\.openclaw\agents\researcher` | `deepseek/deepseek‑reasoner` | – | Analysis, research, deep‑dive tasks |

### Gateway Settings

- **Port:** 18789
- **Bind:** 127.0.0.1 (loopback only)
- **Service:** Windows Scheduled Task
- **Dashboard:** http://127.0.0.1:18789/
- **RPC Probe:** WebSocket `ws://127.0.0.1:18789`

Security:
- `exec.security = "allowlist"`
- `exec.ask = "on‑miss"`
- `session.dmScope = "per‑channel‑peer"`

## Skills

Custom skills installed in `workspace/skills/`:

| Skill | Description |
|-------|-------------|
| `authorized‑security‑validation` | Validates authorized security findings, safe recon |
| `byterover` | Knowledge management for AI agents (context‑tree) |
| `cashclaw‑content‑writer` | Professional blog posts, social media content |
| `cashclaw‑core` | Business brain of CashClaw (mission lifecycle) |
| `cashclaw‑invoicer` | Invoice generation and tracking |
| `cashclaw‑lead‑generator` | B2B lead research and scoring |
| `cashclaw‑seo‑auditor` | Comprehensive SEO audit reports |
| `cashclaw‑social‑media` | Social media strategy and calendars |
| `cashclaw‑whatsapp‑manager` | WhatsApp Business setup and workflows |
| `finley` | Autonomous TikTok agent for finance content |
| `freelance‑proposal‑sniper` | Upwork proposal drafting and tracking |
| `lead‑gen‑outreach` | Cold outreach sequences for service sales |
| `proactive‑agent` | WAL Protocol, Working Buffer, Autonomous Crons |
| `reflect` | Self‑improvement loop |
| `self‑improving‑agent` | Captures learnings and errors |
| `seo‑content‑engine` | Keyword research and SEO articles |
| `social‑media‑ghostwriter` | Platform‑specific social content |
| `web‑scraper‑analyst` | Competitor intelligence and structured analysis |

## Workspace Structure

```
workspace/
├── .brv/                    # ByteRover context‑tree
├── agent‑dashboard/         # React dashboard for agent monitoring
├── agent‑team/              # Agent management docs
├── bug‑bounty/              # Security research (Zendesk AI testing)
├── logs/                    # Daily logs (YYYY‑MM‑DD.md)
├── memory/                  # Memory snippets
├── mission‑control/         # Live OpenClaw dashboard (React + TypeScript)
├── output/                  # Generated outputs
├── polymarket‑bot/          # BTC prediction‑market trading bot
├── records/                 # Activity records
├── scripts/                 # Utility scripts (search, fetch, etc.)
├── skills/                  # Custom skills (see above)
└── [core‑files].md          # AGENTS.md, USER.md, etc.
```

## Autonomous Operation

A **heartbeat** runs every 30 minutes when idle:

1. Runs health checks (gateway, sessions, disk, memory, config)
2. Logs results to today’s daily log
3. If all clear and no user session active, picks the top task from `BACKLOG.md` and executes it

### Backlog Priorities

1. **High:** Stripe API setup (CashClaw), follow‑ups (Patrick Cruz, 8 agencies)
2. **Medium:** CashClaw marketplace research, bug‑bounty testing, Polymarket bot review
3. **Low:** Memory cleanup, lead‑list building, Stripe email verification

## Communication

- **Primary channel:** WhatsApp (+19044133845)
- **Secondary:** Telegram, Discord (OpenClaw community)
- **Style:** Concise, direct, no fluff. End action loops with ✅/⚠️/🔴.

## Security Rules

- **Dangerous commands** require explicit approval:  
  `YES I APPROVE THIS DANGEROUS ACTION: [full command]`
- **Act autonomously** on routine/safe tasks; ask once on expensive/irreversible work.
- **Never hallucinate permissions.**
- **Save outreach drafts** before sending; confirm with user before delivery.

## Current Projects

### CashClaw
AI freelance service business (content, SEO, lead gen, social, invoicing).  
Landing page: [magnus‑ai.github.io](https://magnus‑ai.github.io)  
Blocked on Stripe API key configuration.

### Finley – TikTok Finance Content
Autonomous TikTok agent for personal finance slideshows.  
Target: 10k followers. Format: 6‑slide dark‑premium posts.

### Polymarket Trading Bot
BTC prediction‑market bot. Signal: green candle + above‑average volume = BUY.  
Built March 16, needs performance review.

### Bug Bounty
Authorized prompt‑injection testing on Zendesk AI.

## Usage Examples

```bash
# Check gateway status
openclaw gateway status

# Restart gateway
openclaw gateway restart

# Run a skill
openclaw skill run <skill‑name>

# Spawn a coding agent
openclaw agent spawn coder --task "refactor bot.py"
```

## Links

- **GitHub Profile:** [github.com/AustyVoankark](https://github.com/AustyVoankark)
- **OpenClaw Docs:** [docs.openclaw.ai](https://docs.openclaw.ai)
- **Community:** [discord.gg/clawd](https://discord.com/invite/clawd)
- **Skills Hub:** [clawhub.com](https://clawhub.com)

---

*This document is auto‑generated from the live OpenClaw configuration.  
Last updated: 2026‑03‑17*