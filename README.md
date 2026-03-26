# AI Automation Suite — 3-in-1 n8n Portfolio

![n8n](https://img.shields.io/badge/n8n-84_nodes-orange) ![AI](https://img.shields.io/badge/AI-Provider_Agnostic-blueviolet) ![Claude](https://img.shields.io/badge/Claude-tool__use-blue) ![Gemini](https://img.shields.io/badge/Gemini-swap_ready-green) ![OpenAI](https://img.shields.io/badge/OpenAI-swap_ready-lightgrey) ![License](https://img.shields.io/badge/License-MIT-blue)

3 production-ready AI automation flows in a single n8n file — content factory, customer intelligence, and multi-agent orchestration. All provider-agnostic: swap Claude / OpenAI / Gemini by changing HTTP URL + credential. Parser auto-adapts.

## 30-Second Demo

```bash
# Import into n8n
Open n8n → ⋯ menu → Import from File → workflow.json → Done.

# You get 3 integrated flows, each with its own trigger section.
# Activate whichever ones you need. They run independently.
```

## What's Inside

| # | Flow | Nodes | What It Does | Key Patterns |
|---|------|-------|-------------|--------------|
| 1 | **Content Suite** | 28 | Google Sheets CMS → Route by type (blog/youtube/instagram) → AI generate → Publish | Switch routing, 3-branch pipeline, dual trigger |
| 2 | **Customer Engine** | 31 | Webhook lead scoring + SMS AI chatbot + 2-day follow-up nurturing | Conditional routing, rate limiting, stateful, time-based automation |
| 3 | **Multi-Agent Campaign** | 22 | 3 AI agents (strategy + copy + email) → human approval → publish | Multi-agent, tool_use, HITL |

| | **Total** | **84** | 12 sticky notes for documentation | |

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                  AI Automation Suite — 3-in-1                         │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  FLOW 1: Content Suite (CS)                                          │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Schedule/Manual → Sheet CMS → Find Pending → Route by Type    │  │
│  │   ├─ blog → Prep Body → Gemini → Parse → WordPress           │  │
│  │   ├─ youtube → Extract ID → Transcript → AI → Parse          │  │
│  │   └─ instagram → Prep Caption → AI → Unsplash → [MOCK] Pub  │  │
│  │   └──────────────→ Update Sheet Status ←──────────────────    │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  FLOW 2: Customer Engine (CE)                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Webhook → Validate → AI Classify → Route HOT/WARM/COLD       │  │
│  │   ├─ HOT → Notion + Gmail Alert                               │  │
│  │   └─ WARM/COLD → Notion                                       │  │
│  │                                                                │  │
│  │ SMS In → Parse → History → Context → Rate Limit Check         │  │
│  │   ├─ OK → AI Reply → Send SMS → Log                          │  │
│  │   └─ Limited → Rate Limit Message                             │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  FLOW 3: Multi-Agent Campaign (MA)                                   │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Schedule → Sheet → Agent 1 (Strategy)                         │  │
│  │   ├→ Agent 2 (Copywriter) ──┐                                 │  │
│  │   └→ Agent 3 (Email)     ──┤                                  │  │
│  │ Merge → Build Review → Wait Approval → Route → Update Sheet   │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │ SHARED: Auto-detect Parser (Claude ↔ OpenAI ↔ Gemini)       │    │
│  │ SHARED: Prep Body Pattern (Code node → JSON.stringify)       │    │
│  │ SHARED: Error Monitor + Log per flow                         │    │
│  └──────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────┘
```

## Technical Patterns

**Provider-Agnostic AI** — Every flow auto-detects whether the response came from Claude, OpenAI, or Gemini. Swap provider by changing the HTTP URL + credential — parser adapts automatically.

**Structured Output via tool_use** (Flow 3) — Claude's `tool_choice` forces exact JSON schemas. No regex parsing, no prompt-engineering the output format.

**Prep Body Pattern** — API request bodies built in Code nodes as full JavaScript objects. HTTP node just does `JSON.stringify($json)`. Eliminates JSON escaping bugs that plague n8n expression mode.

**Smart Content Routing** (Flow 1) — Single Google Sheet CMS routes content to blog, YouTube, or Instagram pipelines via Switch node. One trigger, three production channels.

**Stateful Conversation** (Flow 2) — Google Sheets as lightweight database for SMS conversation history. Context window built from last 10 messages per phone number.

**Human-in-the-Loop** (Flow 3) — Webhook-based Wait node pauses execution until human approves or rejects via URL. Review package includes all agent outputs formatted for quick scanning.

**Rate Limiting** (Flow 2) — Per-phone-number daily message cap. Rate check happens before the AI call — saving API costs on abusive traffic.

**Lead Nurturing** (Flow 2) — HOT leads that don't convert get automatic follow-up after 2 days. System checks current lead status before sending — no spam to already-converted leads.

## Business Impact

**Content teams** save 4-6 hours/week automating blog creation, YouTube repurposing, and social scheduling — all from one Google Sheet.

**Sales teams** get instant lead scoring with automatic CRM routing. HOT leads trigger Gmail alerts within seconds.

**Support teams** deploy SMS chatbots with real conversation memory. Customers get intelligent replies 24/7.

**Marketing teams** run full campaign planning with 3 specialized AI agents and built-in approval flow. Strategy, ad copy, and email sequences generated in minutes instead of days.

## Prerequisites

- **n8n** (self-hosted Docker or cloud) — tested on v1.70+
- **AI API key** — Gemini (Content Suite default), Claude (Customer Engine + Multi-Agent default)
- **Google Sheets** — used as CMS + memory + logging

| Flow | Extra Services |
|------|---------------|
| Content Suite | WordPress (blog), Unsplash API (instagram), Transcript service (youtube) |
| Customer Engine | Notion API, Gmail OAuth2 (leads), Twilio account (SMS) |
| Multi-Agent | Claude API with tool_use support |

## Quick Start

### 1. Import

```
n8n → ⋯ menu (top right) → Import from File → workflow.json
```

You'll see 3 flow sections, each with a Sticky Note header and its own trigger(s).

### 2. Configure Credentials

| Credential | Used By | Type |
|-----------|---------|------|
| Gemini API Key | Content Suite | URL parameter |
| Claude API Key | Customer Engine, Multi-Agent | Header Auth (`x-api-key`) |
| Google Sheets OAuth2 | All 3 flows | OAuth2 |
| WordPress API | Content Suite (blog) | Basic Auth |
| Unsplash API | Content Suite (instagram) | Header Auth |
| Notion API | Customer Engine (leads) | Header Auth (`Bearer`) |
| Gmail OAuth2 | Customer Engine (leads) | OAuth2 |
| Twilio API | Customer Engine (SMS) | Basic Auth (SID + Token) |

### 3. Activate

Each flow section has its own trigger — activate only the ones you need.

## AI Provider Swap

| Change | Claude | OpenAI | Gemini |
|--------|--------|--------|--------|
| HTTP URL | `api.anthropic.com/v1/messages` | `api.openai.com/v1/chat/completions` | `generativelanguage.googleapis.com` |
| Credential | `x-api-key` header | `Authorization: Bearer` | URL parameter `key=` |
| Parser | Auto-detect (no change) | Auto-detect (no change) | Auto-detect (no change) |

For Flow 3 (tool_use), also update Prep Body nodes: Claude `tool_use` → OpenAI `function_calling` → Gemini `functionDeclarations`.

## Project Structure

```
n8n-ai-automation-suite/
├── workflow.json       ← Single file, all 3 flows (84 nodes)
├── README.md           ← This file
├── .env.example        ← Reference for all API keys
├── .gitignore
└── LICENSE
```

## Limitations

- **Instagram** runs in mock mode — live publishing requires Meta Developer App approval
- **YouTube** needs a separate Python transcript service (not included in workflow.json)
- **SMS** uses Google Sheets for memory — works for moderate volume, not high-scale
- Tested on n8n v1.70+ self-hosted Docker

## License

MIT

## Author

Built by [Quoc Tri Tran](https://github.com/quoctri) — AI Automation Specialist

→ [GitHub](https://github.com/quoctri) · [Upwork](https://www.upwork.com/freelancers/quoctri)
