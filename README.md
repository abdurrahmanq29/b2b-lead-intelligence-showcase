# B2B Lead Intelligence & Outreach Pipeline — Architecture Showcase

> **Status:** Prototype Demo (Jul 2026) — built as a working local prototype, not actively developed as a live client product. Source code is kept private; this repository documents the system architecture, scraping/scoring pipeline, and walkthrough.

## Overview

A local-first B2B lead discovery and qualification tool built with **Next.js 16 (App Router)**, **TypeScript**, **Prisma + SQLite**, **Playwright**, **Cheerio**, **Gemini 1.5 Flash**, and **SheetJS (`xlsx`)**.

Given a business category and location (for example, `dental clinics` in a target city), the pipeline scrapes Google Maps listings, visits each business website (including `/contact` pages), extracts normalized contact channels and social profiles, audits Instagram and Facebook presence, computes a deterministic `0–100` digital-opportunity score, drafts personalized outreach copy via Gemini, streams live progress logs and Playwright execution video to the dashboard over SSE, and exports sorted `.xlsx` prospect workbooks.

## Verified Prototype Metrics

Captured from the local SQLite database (`prisma/dev.db`) across prototype test runs:

| Metric | Verified Count |
| :--- | :---: |
| Scraped businesses (`Business`) | 131 |
| Extracted business emails | 40 |
| Extracted WhatsApp contacts | 16 |
| AI outreach drafts generated | 28 |
| Business websites audited | 87 |
| Instagram / Facebook profiles linked | 57 / 46 |
| Persisted search sessions (`SearchSession`) | 10 |
| Streamed & logged scan events (`SearchLog`) | 870 |
| Generated opportunity insights (`Insight`) | 188 |

## High-Level Architecture

```mermaid
flowchart LR
    UI["Next.js 16 Dashboard<br/>(React 19 + SSE Client)"]
    SCAN["POST /api/scan<br/>(SSE Stream + Orchestrator)"]
    GM["Playwright<br/>Google Maps Discovery"]
    WEB["Playwright + Cheerio<br/>Website & /contact Crawler"]
    SOC["Playwright<br/>Instagram & Facebook Audit"]
    SCORE["Deterministic Scorer<br/>(0-100 Rubric)"]
    LLM["Gemini 1.5 Flash<br/>JSON Outreach Generator"]
    DB[("SQLite + Prisma<br/>(Business, Session, Logs)")]
    VID["GET /api/videos/[filename]<br/>(HTTP 206 WebM Stream)"]
    XLS["GET /api/export/[sessionId]<br/>(SheetJS .xlsx Export)"]

    UI -->|"Start / Incremental / Refresh"| SCAN
    SCAN --> GM --> WEB --> SOC --> SCORE --> LLM
    SCAN -.->|"SSE progress + video URLs"| UI
    LLM --> DB
    WEB -.->|"Recorded WebM + Poster"| VID --> UI
    DB --> XLS --> UI

    classDef ui fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef crawl fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef core fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef ai fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef store fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class UI,SCAN,VID,XLS ui
    class GM,WEB,SOC crawl
    class SCORE core
    class LLM ai
    class DB store
```

## Key Capabilities

- **Google Maps Discovery:** Language-independent DOM selectors (`button[data-item-id="address"]`, `button[data-item-id^="phone"]`, `a[data-item-id="authority"]`) with incremental scrolling and session-level deduplication.
- **URL Reclassification:** Detects when a business lists an Instagram, Facebook, TikTok, LinkedIn, X/Twitter, or YouTube URL in the Maps website slot and re-routes it to the appropriate social field instead of treating it as a website.
- **Multi-Layer Website & Contact Extraction:** Visits the homepage and up to 6 candidate `/contact` or `/about` URLs (English and Arabic keywords), decoding `mailto:` links, obfuscated text (`at`/`dot`), JSON-LD metadata, Cloudflare `data-cfemail` hex strings, and WhatsApp widgets (`wa.me` / `tel:`).
- **Deterministic Opportunity Scoring (`0–100`):** Scores digital weakness (40 pts), social inactivity >30 days (20 pts), channel presence gaps (20 pts), and data sparsity (20 pts) into three tiers: High (`>70`), Medium (`40–70`), and Established (`<40`).
- **Conditional Gemini Outreach Drafting:** Calls `gemini-1.5-flash` with a 10-second timeout and strict JSON output (`{ strategicFocus, outreachDraft }`) only when an email or WhatsApp contact is available, with deterministic fallback on rate limit or missing key.
- **Live SSE Streaming & Execution Replay:** Streams progress events with 2 KB proxy-flush padding and 15-second heartbeats, while recording Playwright website/social sessions as 720p WebM clips served via HTTP byte-range (`206 Partial Content`) playback.
- **Excel Report Export:** Generates timestamped, score-sorted `.xlsx` prospect sheets with pre-sized columns via `xlsx`.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend & API | Next.js 16.2, React 19.2, TypeScript 5, Server-Sent Events (`ReadableStream`) |
| Browser & HTML Parsing | Playwright 1.59 (headless Chromium + video recording), Cheerio 1.2 |
| Persistence | Prisma 6.4, SQLite (`Business`, `SearchSession`, `SearchLog`, `Insight`, `ScrapingLog`, `Setting`) |
| AI Generation | `@google/generative-ai` (`gemini-1.5-flash`) |
| Export & Geocoding | SheetJS (`xlsx` 0.18), OpenStreetMap Nominatim (`/api/geocode`) |

## Honest Limitations

- **Prototype status:** Built and tested locally as a demo; not deployed as a multi-tenant SaaS or live client product.
- **No automated test suite:** `package.json` includes `next build` and `eslint`, but no Jest/Vitest/Playwright test runner was configured; verification relied on standalone diagnostic scripts and manual end-to-end runs.
- **Scraping fragility:** Instagram and Facebook aggressively enforce login walls and DOM selector changes even when optional session cookies are supplied via `Setting`.
- **Sequential execution & serverless limits:** Leads are processed sequentially to reduce IP-ban risk, and `/api/scan` carries a 300-second `maxDuration` cap, which limits large single-pass scans without incremental resumption.
- **Local browser overhead:** Headless Chromium instances with 720p WebM recording consume noticeable RAM and disk space per run.

## My Role

**Abdur Rahman** — Designed the end-to-end pipeline architecture, data model, deterministic 100-point scoring rubric, and SSE streaming flow; directed the AI-assisted implementation; and debugged Playwright selectors, regional subpath detection, Cloudflare email decoding, and WebM byte-range playback.

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Data model, API surface, scoring rubric, and scraper safeguards.
- [docs/WALKTHROUGH.md](docs/WALKTHROUGH.md) — End-to-end execution walkthrough from query input to `.xlsx` export.
