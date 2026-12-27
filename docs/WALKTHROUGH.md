# Walkthrough — End-to-End Lead Discovery Flow

This walkthrough traces a single scan session through the prototype from dashboard submission to Excel export.

## Execution Sequence

```mermaid
sequenceDiagram
    participant U as User (Dashboard)
    participant API as POST /api/scan (SSE)
    participant P as Playwright + Cheerio
    participant G as Gemini 1.5 Flash
    participant DB as SQLite (Prisma)

    rect rgba(59, 130, 246, 0.12)
        Note over U,P: Phase 1 — Session Init, SSE Flush & Google Maps Discovery
        U->>API: POST { queryType, location, limit, incremental }
        API->>DB: Create or reopen SearchSession (SCANNING)
        API-->>U: SSE: 2KB flush padding + session_established + OP_START
        API->>P: searchGoogleMaps(query, limit, excludeList)
        P-->>API: RawBusinessData[] (name, address, phone, website/social)
    end

    rect rgba(168, 85, 247, 0.12)
        Note over API,DB: Phase 2 — Crawl, 0-100 Score & Conditional Gemini Drafting
        loop For each discovered business
            API->>P: analyzeWebsite(url) + probe /contact pages
            P-->>API: Contacts, socials, WebM video + JPEG poster
            API-->>U: SSE: progress + VIDEO_URL event
            opt Instagram or Facebook URL found
                API->>P: analyzeInstagram / analyzeFacebook
                P-->>API: Accessibility status, followers, last post date
            end
            API->>API: calculateScoreAndReason (0-100 rubric)
            opt Email or WhatsApp available
                API->>G: generateAIEnhancements(lead context)
                G-->>API: { strategicFocus, outreachDraft }
            end
            API->>DB: Upsert Business + Insights + connect SearchSession
        end
    end

    rect rgba(16, 185, 129, 0.12)
        Note over U,DB: Phase 3 — Completion & SheetJS .xlsx Export
        API->>DB: Mark SearchSession COMPLETED
        API-->>U: SSE: complete
        U->>API: GET /api/export/[sessionId]
        API-->>U: leads_<query>_<timestamp>.xlsx
    end
```

## Step-by-Step Breakdown

### 1. Session Initialization & SSE Stream Setup
When a user submits a niche and location from the dashboard, `POST /api/scan` opens a `ReadableStream` SSE response. Immediately upon stream start, the route writes a 2 KB comment padding block (`: <spaces>\n\n`) so Next.js dev/proxy layers flush chunks without buffering, and starts a 15-second `: heartbeat` interval.

Four scan modes are supported through the same endpoint:
- **Discovery Scan (`INITIAL_SCAN`):** Creates a new `SearchSession` and scrapes fresh leads up to `limit`.
- **More Leads (`DEEP_SCAN` / `incremental: true`):** Reopens an existing session, passes already-captured business names as `excludeNames`, and skips duplicates before visiting detail pages.
- **Data Refresh (`REFRESH` / `refreshOnly: true`):** Re-audits websites, social profiles, scores, and drafts for leads already attached to the session without re-running Google Maps search.
- **Session Re-scan (`RE_SCAN`):** Re-runs Maps discovery and full enrichment against an existing session.

### 2. Google Maps Discovery
`LeadScraper.searchGoogleMaps` opens a headless Chromium context (`en-US` locale), navigates to Google Maps search, scrolls the `div[role="feed"]` container up to 10 iterations until `limit` unique `/maps/place/` links are collected, and visits each place page to extract:
- Business name (`aria-label`)
- Address (`button[data-item-id="address"]`, stripping localized prefixes before the first colon)
- Phone (`button[data-item-id^="phone"]` or `a[href^="tel:"]`)
- Authority link (`a[data-item-id="authority"]`), immediately passed through `classifyUrl` so social links placed in the website slot are separated from real domains

### 3. Website Crawl, Contact Probing & Video Replay
For each business with a real website URL, `analyzeWebsite` launches a Playwright context with `recordVideo` enabled (`1280x720` WebM). It:
1. Checks reachability (`HTTP < 400`), detects regional subpaths (e.g., `/ae`, `/om`, `/sa`), and dismisses country-selector splash pages.
2. Parses the homepage HTML with Cheerio (`extractFromHtml`) across five email layers (including Cloudflare `data-cfemail` decoding), WhatsApp widget attributes, `tel:` links, and six social networks.
3. Ranks discovered internal links matching English/Arabic contact keywords (`contact`, `about`, `تواصل`, `اتصل`) plus common fallback paths (`/contact`, `/contact-us`, `/en/contact`, `/about`), probing up to 6 URLs until both email and phone/WhatsApp are captured or the 90-second per-site budget expires.
4. Captures a JPEG poster frame, flushes the WebM recording, and emits a `VIDEO_URL` SSE event. The dashboard replays these recordings on demand through `GET /api/videos/[filename]` using HTTP `206 Partial Content` byte ranges.

### 4. Social Presence Audit
If an Instagram or Facebook URL was found on Maps or the business website, `analyzeInstagram` / `analyzeFacebook` loads the profile with optional cookies stored in `Setting`, checks for login-wall redirects, and extracts accessibility status, follower count, and last post date when reachable.

### 5. Deterministic Scoring & Gemini Outreach
All extracted signals are merged (with phone/WhatsApp deduplication) and scored deterministically via `calculateScoreAndReason`. Leads that have at least one direct outreach channel (`email` or `whatsapp`) are sent to `generateAIEnhancements` (`gemini-1.5-flash`), which refines the 2–3 word `strategicFocus` and writes a tailored outreach message referencing the specific scan insights. Leads without direct contact info retain their deterministic reason and skip the LLM call.

### 6. Persistence & Excel Export
Each lead is upserted into SQLite keyed on `(name, address)` and linked to the active `SearchSession`. At any point after the scan, clicking export calls `GET /api/export/[sessionId]`, which queries the session's leads ordered by `score DESC`, formats 16 columns (company, score, tier label, strategic focus, contact channels, social metrics, and AI outreach draft), applies readable column widths, and downloads `leads_<query>_<timestamp>.xlsx`.

## Sanitized Output Proof Blocks

### 1. Deterministic `0–100` Opportunity Score Object (`scoring.ts`)
```json
{
  "business": "Al Noor Dental Care (Sanitized)",
  "score": 80,
  "tier": "High Opportunity",
  "dimensions": {
    "digital_weakness": 40,
    "social_inactivity_gt_30d": 10,
    "channel_presence_gap": 10,
    "data_sparsity": 20
  },
  "insights": [
    "No Website",
    "Missing Facebook",
    "Instagram Inactive >30 Days"
  ],
  "reason": "No Website • Missing Facebook"
}
```

### 2. Gemini 1.5 Flash Outreach Response (`llm.ts`)
Invoked only when `email` or `whatsapp` is present (10-second `AbortController` timeout + deterministic fallback):
```json
{
  "strategicFocus": "Website + Booking Funnel",
  "outreachDraft": "Hi team — noticed your clinic has strong Google Maps visibility but no dedicated website or online booking link, and Instagram has been quiet for over a month. Happy to share a 2-minute breakdown of a lightweight booking page that captures Maps traffic directly."
}
```

### 3. SheetJS `.xlsx` 16-Column Export Specification (`/api/export/[sessionId]`)
Sorted by `score DESC` into `leads_<query>_<timestamp>.xlsx`:

| Cols | Fields Included |
| :--- | :--- |
| `1–4` | `Business Name`, `Category`, `Address`, `Maps Phone` |
| `5–8` | `Opportunity Score (0–100)`, `Tier Label`, `Strategic Focus`, `Top Insights` |
| `9–12` | `Website URL`, `Extracted Email`, `WhatsApp Number`, `Contact Source` |
| `13–16` | `Instagram URL & Followers`, `Instagram Last Post`, `Facebook URL & Followers`, `AI Outreach Draft` |

## Verification Notes

- Verified against the local SQLite prototype database: **131** businesses across **10** sessions, **40** extracted emails, **16** WhatsApp contacts, **28** AI outreach drafts, and **870** persisted log events.
- Known gap: No automated unit/integration test suite was built for this prototype; future productionization would add Vitest unit tests for `scoring.ts` and `normalize.ts`, proxy rotation, and a background job queue to replace the 300-second synchronous SSE route.
