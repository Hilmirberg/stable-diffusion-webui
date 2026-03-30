# Iceland Widget — Technical Architecture Plan

## Context

This plan covers the design and v1 implementation of a multi-platform Iceland information widget. It is **not related to Stable Diffusion** — this repo is the current development workspace. The widget is part of a broader apps universe that includes a travel companion app, sharing a common backend and agent infrastructure.

**Goal:** A zero-friction, AI-driven Iceland information hub accessible from any device via URL — no installation required.

---

## Core Principle: Zero-Friction Access

No app install. No taskbar. No commitment. Just a URL.

- Delivered as a **Progressive Web App (PWA)** — works in any browser, optionally "Add to Home Screen" on iOS/Android
- Embeddable as an `<iframe>` or web component in any third-party site or app
- Shares backend services with the travel companion app
- Shareable via link, QR code, or NFC tag

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                 AI AGENT LAYER (24/7)                │
│  WeatherAgent │ CamAgent │ SocialAgent │ NewsAgent   │
│         PersonalizationAgent (per user)              │
└─────────────────────────┬───────────────────────────┘
                          │  writes to
                          ▼
┌─────────────────────────────────────────────────────┐
│              CONTENT DATABASE (SQLite → Postgres)    │
│  facts │ daily_highlights │ webcam_snapshots         │
│  social_posts │ news_items │ weather_cache           │
│  user_profiles │ personalized_feeds                  │
└─────────────────────────┬───────────────────────────┘
                          │  read by
                          ▼
┌─────────────────────────────────────────────────────┐
│    UNIVERSAL REST API + MCP SERVER (FastAPI)         │
│  /api/v1/weather  /cams  /news  /facts               │
│  /daily  /feed  /aurora  /experience                 │
│  + MCP tools for parent agent network                │
└────────┬─────────────┬──────────────┬───────────────┘
         │             │              │
         ▼             ▼              ▼
  ┌──────────┐  ┌───────────┐  ┌────────────────┐
  │ PWA Web  │  │ Travel    │  │ Future native  │
  │ Widget   │  │ Companion │  │ macOS/iOS/     │
  │ (no      │  │ App       │  │ Android/Win    │
  │ install) │  │           │  │ widgets        │
  └──────────┘  └───────────┘  └────────────────┘
```

---

## Project Structure

```
iceland-widget-backend/
├── main.py                      # FastAPI app entrypoint
├── mcp_server.py                # MCP server (exposes tools to agent network)
├── database.py                  # SQLite (dev) / PostgreSQL (prod)
├── models.py                    # Pydantic + SQLAlchemy models
├── routers/
│   ├── facts.py                 # GET /api/v1/facts
│   ├── weather.py               # GET /api/v1/weather
│   ├── cams.py                  # GET /api/v1/cams
│   ├── social.py                # GET /api/v1/social
│   ├── news.py                  # GET /api/v1/news
│   ├── daily.py                 # GET /api/v1/daily
│   ├── feed.py                  # GET /api/v1/feed?user_token=
│   └── experience.py            # GET/POST /api/v1/experience
├── agents/
│   ├── scheduler.py             # APScheduler, registers all agents
│   ├── weather_agent.py         # Runs every 10 min
│   ├── cam_agent.py             # Runs every 5 min
│   ├── social_agent.py          # Runs every 30 min
│   ├── news_agent.py            # Runs every 15 min
│   └── personalization_agent.py # On-demand + nightly batch
├── services/
│   ├── llm.py                   # Pluggable LLM interface
│   ├── aurora.py                # KP index → aurora forecast
│   └── image_analysis.py        # Webcam frame scoring
├── data/
│   ├── facts.json               # ~30 seed Iceland facts
│   ├── webcams.json             # Webcam sources
│   └── news_sources.json        # RSS feed registry
└── requirements.txt

iceland-widget-frontend/
├── index.html
├── manifest.json                # PWA manifest
├── sw.js                        # Service worker (offline)
├── src/
│   ├── app.js
│   ├── views/
│   │   ├── DashboardView.js
│   │   ├── WeatherView.js
│   │   ├── CamsView.js
│   │   ├── SocialView.js
│   │   ├── NewsView.js
│   │   └── DailyView.js
│   └── embed.js                 # For third-party embedding
└── styles/widget.css
```

---

## AI Agents (run 24/7)

### WeatherAgent — every 10 min
- Fetches raw data from open-meteo.com (Iceland grid)
- Applies custom calculations: wind chill, aurora probability (KP index via NOAA), road conditions
- LLM generates human-friendly narrative summaries per region
- Stores structured + narrative weather

### CamAgent — every 5 min
- Polls webcam sources: **livefromiceland.is**, **vegagerdin.is** (road authority), **vedur.is** (Met Office), **RÚV**, aurora community cams
- Captures snapshots, scores visibility + dramatic value
- Flags spectacular frames (northern lights, dramatic skies)

### NewsAgent — every 15 min
- Scrapes RSS: mbl.is, visir.is, ruv.is, icelandreview.com, iceland.is
- LLM translates Icelandic → English where needed
- Categorizes: nature / events / travel / culture / emergency
- Flags urgent items: eruption alerts, road closures, weather warnings

### SocialAgent — every 30 min
- Scrapes public Icelandic accounts and hashtags (#Iceland, #Ísland, #norðurljós)
- AI summarizes trends
- Stores curated references (URLs + metadata only, no content copy)

### PersonalizationAgent — on-demand + nightly
- Builds per-user feed based on travel mode, location, history, companion app data

---

## Pluggable LLM Interface

```python
class LLMProvider(ABC):
    async def summarize(text, context) -> str
    async def translate(text, target_lang) -> str
    async def curate(items, user_profile) -> list

# Implementations
AnthropicProvider    # Claude API
OpenAIProvider       # Any OpenAI-compatible endpoint
MCPBridgeProvider    # Delegates to parent agent via MCP
LocalProvider        # Ollama fallback
```

Configured via `LLM_PROVIDER` environment variable.

---

## MCP Server (Agent Network Integration)

Exposes Iceland data as callable tools for the parent agent network:

| MCP Tool | Description |
|----------|-------------|
| `get_iceland_weather` | Weather narrative + data (region or coordinates) |
| `get_live_cams` | Current webcam snapshots + scores |
| `get_news` | Latest news by category / language |
| `get_daily_highlight` | Today's curated highlight |
| `get_personalized_feed` | User-specific ranked feed |
| `get_aurora_forecast` | Aurora probability at coordinates |
| `get_trending_social` | Trending Icelandic social content |

---

## REST API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/daily` | Today's AI-curated highlight |
| GET | `/api/v1/weather?region=` | AI weather narrative + data |
| GET | `/api/v1/weather?lat=&lon=` | Hyperlocal weather + aurora |
| GET | `/api/v1/cams` | Webcam list + latest snapshots |
| GET | `/api/v1/cams/featured` | Today's most spectacular cam |
| GET | `/api/v1/social` | Trending Icelandic social posts |
| GET | `/api/v1/news` | Latest news, categorized |
| GET | `/api/v1/facts` | Iceland fact cards |
| GET | `/api/v1/aurora?lat=&lon=` | Aurora probability + viewing spots |
| GET | `/api/v1/feed?token=` | Personalized ranked feed |
| POST | `/api/v1/experience` | Sync travel mode from companion app |

---

## Travel Mode Personalization

| Mode | Audience | Widget Focus |
|------|----------|-------------|
| `exploring` | Planning a trip | Facts, inspiration, best seasons |
| `here_now` | In Iceland now | Live weather, nearby cams, today's events, road alerts |
| `local` | Icelandic resident | Local news, social, daily weather |
| `post_visit` | Returned traveller | Memories, related facts, "did you know" |
| `fan` | Never been, just loves Iceland | Nature, cams, trivia, aurora alerts |

---

## PWA Access Modes

| Mode | How |
|------|-----|
| Full dashboard | Open URL in browser |
| Embeddable widget | `<script src="embed.js">` on any site |
| Home screen icon | "Add to Home Screen" on mobile |
| iFrame embed | `<iframe src="?mode=compact">` |
| Future native | Same API, native UI skins per platform |

---

## External Services (all free for v1)

| Service | Used For |
|---------|---------|
| open-meteo.com | Weather data by coordinates |
| NOAA SWPC | KP index for aurora forecasting |
| Overpass API | OSM points of interest near location |
| livefromiceland.is | Curated landscape webcams |
| vegagerdin.is | Road authority cameras |
| vedur.is | Met Office webcams |
| RÚV | State broadcast cameras |
| mbl.is / visir.is / ruv.is RSS | Icelandic news |

---

## V1 Build Order

1. Backend skeleton — FastAPI, database, empty routers
2. Pluggable LLM interface — abstract + provider implementations
3. Seed data — 30 facts, webcam URLs, RSS feeds
4. WeatherAgent + `/api/v1/weather` + aurora forecast
5. CamAgent + `/api/v1/cams`
6. NewsAgent + `/api/v1/news`
7. DailyAgent (highlights from existing content)
8. MCP server — exposes all tools to agent network
9. PWA frontend — weather, cams, news, daily highlight dashboard
10. Facts cards in frontend
11. SocialAgent + social feed
12. Personalization (after companion app integration)

---

## Verification

1. `cd iceland-widget-backend && pip install -r requirements.txt && uvicorn main:app --reload`
2. `GET /api/v1/facts` → returns fact cards JSON
3. `GET /api/v1/daily` → returns today's highlight
4. `GET /api/v1/weather?lat=64.1355&lon=-21.8954` → Reykjavik weather + aurora forecast
5. `GET /api/v1/cams` → webcam metadata list
6. `GET /api/v1/news` → latest categorized news
7. Open `iceland-widget-frontend/index.html` → widget renders with live data
8. `GET /docs` → FastAPI auto-docs show all endpoints
9. MCP server responds to `get_iceland_weather` tool call from parent agent

---

*Branch: `claude/macos-widget-scope-vi0UT` in `hilmirberg/stable-diffusion-webui`*
