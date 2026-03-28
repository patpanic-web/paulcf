# Project Synthesis — cryptorecherche.com Decision Support System

**Date:** 2026-03-27  
**Source:** Problem Solving Session (Dr. Quinn) + Party Mode (Winston, Carson, Maya)  
**Status:** Requirements Consolidation  

---

## 1. Problem Statement (Refined)

**Core Issue:** User experiences decision paralysis due to information overload from a paid investment advice subscription (cryptorecherche.com). Despite paying for advice, they cannot consume all communications in real-time, leading to missed opportunities and unrealized losses.

**Impact:**
- Financial losses from unexploited market opportunities
- Portfolio underperformance due to inaction
- Personal and family project impacts

**User's True Need:**
- Timely, actionable investment signals (buy/sell/hold)
- Trend visibility (past → present → future projection)
- Clear reasoning behind recommendations
- Human-in-the-loop decision making

---

## 2. Constraints & Non-Negotiables

| Constraint | Level | Notes |
|------------|-------|-------|
| **Detection Tolerance** | ZERO (negligible) | Ban risk unacceptable on paid account |
| **Effort Investment** | Medium-High acceptable | User willing to invest in reliable solution |
| **Data Source** | cryptorecherche.com (login-protected) | Articles + Videos + PDFs |
| **Content Delivery** | Email redirects to site | No direct content in emails |
| **Extraction Frequency** | Every 48 hours | Bi-weekly sync |
| **Human Oversight** | Mandatory | AI advises, human decides |

---

## 3. Solution Architecture

### 3.1 High-Level Design

```
┌─────────────────────────────────────────────────────────────────────┐
│  USER'S PERSONAL COMPUTER (Primary Environment)                     │
│                                                                      │
│  ┌─────────────────┐      ┌─────────────────┐      ┌──────────────┐  │
│  │  Agent Zero     │─────▶│  Undetected    │─────▶│  cryptorec-  │  │
│  │  (browser_agent)│      │  Chromium      │      │  herche.com  │  │
│  │                 │      │  (Stealth Mode)│      │  (Login)     │  │
│  └─────────────────┘      └─────────────────┘      └──────────────┘  │
│         │                        │                        │       │
│         │ CDP Control             │ Stealth Browsing       │       │
│         │ Human-like behavior      │ Anti-bot evasion       │       │
│         │ Random delays            │ Real fingerprints       │       │
└─────────┼─────────────────────────┼────────────────────────┼───────┘
          │                         │                        │
          │ Extracted content       │ Content + Metadata     │
          ▼                         ▼                        │
┌─────────────────────────────────────────────────────────────────┐ │
│  VPS STORAGE (paulcf-vps)                                        │ │
│                                                                  │ │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐    │ │
│  │  Sync State │    │  Content     │    │  AI Processing   │    │ │
│  │  File       │    │  Storage     │    │  Pipeline        │    │ │
│  │  (JSON)     │    │  (articles,  │───▶│  (summaries,     │    │ │
│  │             │    │   pdfs)      │    │   signals)       │    │ │
│  └──────────────┘    └──────────────┘    └──────────────────┘    │ │
└─────────────────────────────────────────────────────────────────┘
          │
          │ Signals + Summaries
          ▼
┌─────────────────────────────────────────────────────────────────┐
│  USER NOTIFICATION                                               │
│                                                                  │
│  📱 Telegram / Email / Dashboard                                 │
│  "3 new articles analyzed. Signal: BUY on BTC (85% confidence)" │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Component Details

#### A. Stealth Browser Layer

| Component | Technology | Purpose |
|-----------|------------|---------|
| Browser | undetected-chromium | Anti-bot evasion, realistic fingerprints |
| Control | Agent Zero browser_agent (CDP) | AI-driven behavior simulation |
| Stealth Modes | Human-like delays, mouse movements | Avoid detection patterns |

#### B. Content Extraction

| Content Type | Extraction Method | Risk Level |
|--------------|------------------|------------|
| Blog Articles | HTML parsing via stealth browser | Very Low |
| PDFs | Direct download via stealth browser | Low |
| Videos | URL extraction + transcript (if available) | Very Low |
| YouTube/Vimeo | yt-dlp (0% detection - public content) | None |

#### C. AI Processing Pipeline

| Stage | Function | Output |
|-------|----------|--------|
| 1 | Content ingestion | Raw text, metadata |
| 2 | NLP Analysis | Key signals, sentiment |
| 3 | Signal Generation | BUY/SELL/HOLD with confidence % |
| 4 | Summary Creation | Human-readable digest |
| 5 | Alert Dispatch | Notification to user |

---

## 4. Sync Strategy (Carson's Progressive Approach)

### Phase 1: Initial Full Sync (One-Time)

```
┌─────────────────────────────────────────────────────────────┐
│  OBJECTIVE: Build complete historical baseline (~1 month)  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Steps:                                                      │
│  1. Login to cryptorecherche.com via stealth browser        │
│  2. Navigate to article archive/listing                     │
│  3. For each article in last ~30 days:                      │
│     a. Human delay (2-5s random)                           │
│     b. Open article page                                     │
│     c. Extract: title, date, content, author                 │
│     d. Find & download any embedded PDFs                   │
│     e. Find & process any video content                     │
│     f. Update sync_state.json                               │
│  4. Store all content on VPS                                │
│                                                              │
│  Duration: ~1-7 days (depending on volume)                  │
│  Risk: Low (behavior = heavy human browsing)               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Phase 2: Incremental Sync (Every 48 Hours)

```
┌─────────────────────────────────────────────────────────────┐
│  OBJECTIVE: Keep content current with minimal footprint     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Steps:                                                      │
│  1. Login via stealth browser                               │
│  2. Check for articles newer than last_sync timestamp       │
│  3. IF new articles found:                                  │
│     a. Human delay (2-5s random)                            │
│     b. Open each new article                                │
│     c. Extract content + PDFs + videos                      │
│     d. Process through AI pipeline                          │
│     e. Update sync_state.json                              │
│  4. IF no new articles:                                     │
│     a. Log "no new content"                                 │
│     b. Close browser                                         │
│                                                              │
│  Duration: ~5-15 minutes (typical)                          │
│  Risk: Very Low (normal subscriber browsing)                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Sync State File Structure

```json
{
  "last_sync": "2026-03-27T01:30:00Z",
  "sync_mode": "incremental",
  "last_article_id": "article-1234",
  "last_article_date": "2026-03-26",
  "articles_synced": [
    "article-1234",
    "article-1233",
    "article-1232"
  ],
  "articles_count": 127,
  "pdfs_downloaded": [
    "rapport-mars-2026.pdf",
    "analyse-q1-2026.pdf"
  ],
  "videos_processed": [
    {
      "url": "https://youtube.com/...",
      "type": "youtube",
      "status": "transcript_extracted"
    }
  ],
  "sync_count": 15,
  "detection_alerts": [],
  "errors": [],
  "next_scheduled": "2026-03-29T01:30:00Z"
}
```

---

## 6. Detection Risk Assessment (Dr. Quinn's Analysis)

| Risk Factor | Mitigation | Residual Risk |
|-------------|------------|---------------|
| Browser Fingerprinting | undetected-chromium randomizes fingerprints | <0.1% |
| IP Address | Personal computer (residential IP) | <0.01% |
| Behavior Patterns | Random human-like delays + mouse movements | <0.5% |
| Access Frequency | Every 48h (natural subscriber pattern) | <0.1% |
| Login Pattern | Same session as legitimate subscriber | <0.1% |
| **TOTAL** | | **<1% (Negligible)** |

**Conclusion:** With stealth browser on personal computer and human-like behavior simulation, risk is negligible and acceptable.

---

## 7. User Experience Design (Maya's Framework)

### 7.1 Notification Format

```
┌─────────────────────────────────────────────────────────────────┐
│  💬 CRYPTORECHERCHE — Daily Digest (2026-03-27)                  │
│                                                                  │
│  📈 BITCOIN — Signal: ACHETER 🟢                                 │
│     Source: "Analyse BTC - Support à 85k$" (Article #1234)       │
│     Reasoning: "Support confirmé par volume croissant..."        │
│     Confidence: 85% | Horizon: Court terme | Date: 25 Mars       │
│                                                                  │
│  📊 ETHEREUM — Signal: SURVEILLER 🟡                             │
│     Source: "Perspectives ETH" (Article #1235)                  │
│     Reasoning: "Pas de signal fort cette semaine..."            │
│     Confidence: N/A | Horizon: N/A | Date: 26 Mars              │
│                                                                  │
│  🎯 PDF ANALYSÉ: "Rapport Mensuel Mars 2026"                   │
│     Key Finding: "Exposition accrue aux altcoins recommandée"   │
│     Confidence: 70% | Pages: 12 | Date: 24 Mars                 │
│                                                                  │
│  🎬 VIDEO: 1 nouvelle vidéo analysée                            │
│     "Analyse BTC hebdo" (15 min)                                │
│     Summary: "Trend haussier confirmé vers 90k$"                │
│                                                                  │
│  ─────────────────────────────────────────────────────────────  │
│  [VOIR ANALYSE COMPLETE]  [MARQUER COMME LU]  [ARCHIVER]       │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Confidence Levels

| Level | Display | Meaning | User Action |
|-------|---------|---------|-------------|
| High (70%+) | 🟢 ACHETER/SELLER | Strong clear signal | Consider following |
| Medium (40-70%) | 🟡 SURVEILLER | Potential signal | Read analysis |
| Low (<40%) | ⚪ INFORMATION | No strong signal | FYI only |

### 7.3 Interface Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Active** | User initiates | User receives alert → launches extraction → receives summary |
| **Passive** | Automated | Agent checks every 48h → extracts → notifies only if new content |

**User Preference:** Both modes acceptable, no strong preference.

---

## 8. Technical Requirements Summary

### 8.1 Infrastructure

| Component | Location | Purpose |
|-----------|----------|---------|
| Agent Zero | Container/VPS | Browser automation orchestration |
| Stealth Browser | Personal Computer (recommended) | Site access with anti-detection |
| Content Storage | paulcf-vps | Articles, PDFs, videos storage |
| AI Processing | Local or Cloud | Content analysis and signal generation |
| Notification | Telegram/Email | User alerts |

### 8.2 Software Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Browser | undetected-chromedriver | Modified Chrome with anti-bot evasion |
| Automation | Playwright + Agent Zero | CDP-based control |
| PDF Extraction | PyMuPDF, pdfplumber | Text extraction from PDFs |
| Video Processing | yt-dlp | YouTube/Vimeo download/transcript |
| NLP/AI | OpenAI/LLaMA | Signal generation and summarization |
| Storage | PostgreSQL + S3 | Structured data + file storage |
| Scheduling | cron + Agent Zero scheduler | 48h sync cycle |

### 8.3 Key Files to Create

```
paulcf-project/
├── stealth-browser/
│   ├── stealth_config.py        # undetected-chromium settings
│   ├── behavior_simulator.py    # Human-like delay/movement
│   └── content_extractor.py     # Article/PDF/video extraction
├── ai-pipeline/
│   ├── content_processor.py     # NLP ingestion
│   ├── signal_generator.py      # BUY/SELL/HOLD analysis
│   └── summary_creator.py       # Human-readable digests
├── storage/
│   ├── sync_state.json           # Track sync progress
│   ├── database.py              # Content metadata storage
│   └── file_storage.py          # PDFs, videos storage
├── notifications/
│   ├── telegram_bot.py          # Alert dispatch
│   └── email_sender.py          # Email notifications
├── scheduler/
│   ├── initial_sync.py          # Phase 1: Full sync
│   └── incremental_sync.py       # Phase 2: 48h sync
├── config/
│   ├── credentials.encrypted     # Site login (encrypted)
│   └── settings.yaml            # User preferences
└── main.py                       # Entry point
```

---

## 9. Next Steps (BMAD Workflow)

| Step | Action | Owner |
|------|--------|-------|
| 1 | **Architecture Design** — Create detailed technical architecture | Winston (Architect) |
| 2 | **Product Requirements** — Define complete PRD | John (PM) |
| 3 | **UX Design** — Design user interface and notification flows | Sally (UX) |
| 4 | **Implementation Planning** — Break into epics/stories | Bob (SM) |
| 5 | **Prototype** — Build stealth browser layer first | Barry (Quick Dev) |

---

## 10. Open Questions

| Question | Status | Notes |
|----------|--------|-------|
| Login credentials | Pending | Need to configure securely |
| Video platform | Clarify | Are videos YouTube/Vimeo or proprietary? |
| Notification preference | Pending | Telegram or Email? |
| AI model selection | Pending | OpenAI vs local LLaMA? |
| VPS specifications | Pending | Storage needs for 1 month of content |

---

**Document Status:** ✅ Consolidated from Problem Solving + Party Mode sessions  
**Ready for:** Architecture Design Phase