# Architecture — B2B Lead Intelligence Pipeline

This document details the component boundaries, database schema, scoring rubric, API contracts, and operational safeguards implemented in the prototype.

## System Components

```mermaid
flowchart TD
    subgraph Client["Dashboard (src/app/page.tsx)"]
        FORM["Search Form & Filters"]
        FEED["Live SSE Log Feed"]
        PLAYER["WebM Replay Viewer"]
        TABLE["Scored Lead Table & Outreach Drawer"]
    end

    subgraph API["Next.js App Router API (src/app/api/)"]
        SCAN["POST /api/scan"]
        SESS["GET /api/sessions & [id]"]
        LOGS["GET /api/sessions/[id]/logs"]
        EXP["GET /api/export/[sessionId]"]
        VID["GET /api/videos/[filename]"]
        SET["GET/POST /api/settings"]
        GEO["GET /api/geocode"]
    end

    subgraph Core["Core Libraries (src/lib/)"]
        SCRAPER["LeadScraper (scraper.ts)"]
        NORM["Contact & URL Normalizer (normalize.ts)"]
        SCORER["Opportunity Scorer (scoring.ts)"]
        LLM["Gemini JSON Client (llm.ts)"]
        PRISMA[("Prisma Client (prisma.ts)")]
    end

    FORM --> SCAN
    SCAN --> SCRAPER
    SCRAPER --> NORM
    SCAN --> SCORER
    SCAN --> LLM
    SCAN --> PRISMA
    SCAN -.->|"SSE stream"| FEED
    TABLE --> EXP
    PLAYER --> VID
    FORM --> GEO
    FORM --> SET
    SESS --> PRISMA
    LOGS --> PRISMA

    classDef ui fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef api fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef crawl fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef ai fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef store fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class FORM,FEED,PLAYER,TABLE ui
    class SCAN,SESS,LOGS,EXP,VID,SET,GEO,SCORER api
    class SCRAPER,NORM crawl
    class LLM ai
    class PRISMA store

    style Client fill:none,stroke:#60a5fa,stroke-width:2px,stroke-dasharray:5 5
    style API fill:none,stroke:#34d399,stroke-width:2px,stroke-dasharray:5 5
    style Core fill:none,stroke:#fbbf24,stroke-width:2px,stroke-dasharray:5 5
```

## Data Model (Prisma / SQLite)

The schema (`prisma/schema.prisma`) models six tables:

| Model | Purpose | Key Constraints / Fields |
| :--- | :--- | :--- |
| `SearchSession` | Tracks a discovery run (`IDLE`, `SCANNING`, `COMPLETED`, `FAILED`) | `queryType`, `location`, `limit`, `filters` JSON, M:N relation to `Business` |
| `Business` | Canonical lead record with contacts, social metrics, score, and outreach draft | `@@unique([name, address])`, raw JSON snapshots (`rawGoogleData`, `rawWebsiteData`, `rawInstagramData`, `rawFacebookData`) |
| `Insight` | Individual weakness/gap tags linked to a business | `text`, `businessId` (`onDelete: Cascade`) |
| `SearchLog` | Persisted SSE timeline events (`progress`, `error`, `complete`, `video`) | `sessionId`, `type`, `message`, `status`, `timestamp` |
| `ScrapingLog` | Per-step execution audit log (`GoogleMaps`, `Website`, `Instagram`) | `step`, `status`, `error`, `timeTakenMs` |
| `Setting` | Key-value runtime settings (e.g., optional social cookies) | `key @unique`, `value` |

Using `@@unique([name, address])` on `Business` lets incremental and refresh scans upsert records cleanly without creating duplicate company entries across sessions.

## Deterministic Opportunity Scoring (`src/lib/scoring.ts`)

A higher score means a **larger digital-marketing gap** (stronger sales opportunity), capped at `100`:

| Dimension | Max Points | Trigger Rules |
| :--- | :---: | :--- |
| **Digital Weakness** | 40 | No website (`+40`), broken/unreachable website (`+30`), reachable site missing contact info (`+20`) |
| **Activity Level** | 20 | Accessible Instagram with last post `>30` days old (`+10`); accessible Facebook with last post `>30` days old (`+10`) |
| **Presence Gap** | 20 | Missing website + Instagram + Facebook (`+20`); missing either Instagram or Facebook (`+10`) |
| **Data Consistency** | 20 | Confidence score `<50` due to missing phone/website/address on Maps (`+20`) |

### Tier Labels & Reason Derivation
- `score > 70` → **High Opportunity**
- `40 <= score <= 70` → **Medium Opportunity**
- `score < 40` → **Established Presence**

When weakness insights exist, the top two unique insights form the summary reason (e.g., `No Website • Missing Instagram`). For established leads with zero weakness flags, the scorer assigns an optimization focus based on follower count and posting recency (`Social Audience Growth`, `Cross-Platform Scaling`, `Content Engagement Boost`, or `Advanced Conversion Funnel`).

## Scraping & Normalization Pipeline

1. **URL Classification (`classifyUrl`):** Before crawling a website URL from Google Maps, the normalizer checks against 9 social platform patterns (Instagram, Facebook, X/Twitter, TikTok, LinkedIn, YouTube, WhatsApp, Snapchat, Pinterest). Misplaced social URLs are moved to their dedicated fields and cleared from `website`.
2. **Regional Path & Splash Handling:** `detectLocalPath` inspects links against regional slug tables (UAE, Oman, Saudi Arabia, Qatar, Kuwait, Bahrain, Pakistan) based on the Maps address, and handles region-selector splash screens before extracting contact info.
3. **5-Layer Email Extraction (`extractFromHtml`):**
   - Explicit `mailto:` links
   - Body text regex with anti-spam de-obfuscation (`[at]` / `(dot)`)
   - Hidden `<meta>` tags and `application/ld+json` Schema.org blocks
   - Cloudflare `data-cfemail` XOR hex decoding
   - Junk filtering (drops `sentry.io`, `wix.com`, `example.com`, `noreply`, image filenames) and business-prefix prioritization (`info@`, `contact@`, `sales@`, `hello@`, `reach@`, `support@`)
4. **Contact Normalization (`normalizePhoneNumber`, `deduplicateContactInfo`):** Converts leading `00` to `+`, validates 7–16 digits (E.164 bounds), and prefers international-prefixed or longer numbers when merging Maps, website, and WhatsApp numbers.
5. **Runtime Safeguards:**
   - Hard `Promise.race` cap of `120s` per website crawl
   - `90s` time budget across candidate `/contact` probes (max 6 URLs)
   - Early exit once both an email and a phone/WhatsApp number are found
   - Optional cookie injection (`applyCookies`) for Instagram/Facebook contexts with login-wall detection

## LLM Integration (`src/lib/llm.ts`)

- Model: `gemini-1.5-flash` via `@google/generative-ai`.
- Invocation guard: Triggered only when `finalEmail || finalWa` is present, avoiding wasted API calls on uncontactable leads.
- Contract: Requests strict JSON `{ "strategicFocus": "...", "outreachDraft": "..." }`, strips Markdown code fences if returned, enforces a 10-second `AbortController` timeout, and falls back to a deterministic template if the API key is absent or rate-limited.

## API Surface Summary

| Endpoint | Method | Responsibility |
| :--- | :---: | :--- |
| `/api/scan` | `POST` | Runs initial, incremental (`DEEP_SCAN`), re-scan, or `refreshOnly` pipelines; streams SSE events (`progress`, `session_established`, `operation_marker`, `video`, `complete`) |
| `/api/sessions` | `GET` | Lists sessions ordered by `updatedAt` with lead counts |
| `/api/sessions/[id]` | `GET` / `DELETE` | Fetches full session leads or removes a session |
| `/api/sessions/[id]/logs` | `GET` | Returns persisted `SearchLog` history for a session |
| `/api/export/[sessionId]` | `GET` | Streams score-sorted `.xlsx` workbook via SheetJS |
| `/api/videos/[filename]` | `GET` | Streams recorded Playwright `.webm` files with HTTP `206` byte-range support |
| `/api/settings` | `GET` / `POST` | Reads/updates runtime settings (cookie strings) |
| `/api/geocode` | `GET` | Proxies OpenStreetMap Nominatim lookups for map preview |
