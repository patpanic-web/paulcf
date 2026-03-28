---
stepsCompleted: [1, 2]
inputDocuments:
  - /a0/usr/projects/paulcf/.a0proj/_bmad-output/planning-artifacts/problem-solving-2026-03-27.md
  - /a0/usr/projects/paulcf/.a0proj/_bmad-output/planning-artifacts/project-synthesis-2026-03-27.md
workflowType: 'architecture'
project_name: 'paulcf'
user_name: 'User'
date: '2026-03-27'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**
1. **Content Extraction:** Extract articles, PDFs, and video transcripts from cryptorecherche.com (login-protected) every 48 hours.
2. **Stealth Operation:** Use undetected-chromium with human-like behavior to avoid detection.
3. **Progressive Sync:** Initial full sync (~1 month historical) followed by incremental updates.
4. **AI Processing:** Analyze content and generate investment signals (BUY/SELL/HOLD) with confidence and reasoning.
5. **Notification:** Deliver daily digest via Telegram/Email with actionable signals and summaries.
6. **Human-in-the-Loop:** User retains decision authority; system only advises.
7. **State Tracking:** Maintain sync_state.json to track last sync, processed articles, errors.
8. **Storage:** Store raw content and processed results on VPS (paulcf-vps).
9. **Credentials Management:** Securely store login credentials for the site.
10. **Reliability:** Handle errors and retry mechanisms; continue operation despite transient failures.

**Non-Functional Requirements:**
- **Security:** Zero detection risk (negligible acceptable), encrypted credentials, secure storage.
- **Performance:** Incremental sync expected to complete within 5-15 minutes; initial sync may span days.
- **Availability:** Run automated every 48h; system must not miss scheduled runs.
- **Maintainability:** Modular design allowing component updates (browser, AI, storage) independently.
- **Scalability:** Handle up to 1-2 months of content (~100-200 articles) with efficient storage.
- **Auditability:** Logging of all actions, detection alerts, errors for review.
- **Usability:** Clear notifications with actionable signals, confidence levels, and links to source.

**Scale & Complexity:**
- **Primary domain:** Full-stack web automation + AI pipeline + notifications.
- **Complexity level:** Medium-High due to stealth browser anti-detection, AI integration, scheduling reliability, and credential security.
- **Estimated architectural components:** 8-10.
- **Cross-cutting concerns:** Security, stealth/avoidance, scheduling, error handling, observability.

### Technical Constraints & Dependencies
- Use undetected-chromium on personal computer (residential IP).
- VPS (paulcf-vps) for storage and processing.
- AI model choice open (OpenAI vs local LLaMA).
- Notification channel undecided (Telegram/Email).
- Videos: transcript extraction only; no streaming download.
- No direct email content access; site is sole source.

### Cross-Cutting Concerns Identified
- **Security:** Credential encryption, secure storage, minimal data exposure.
- **Stealth/Anti-Detection:** Browser fingerprint randomization, human-like delays, IP masking.
- **Scheduling & Reliability:** 48h automated sync with failure recovery and alerting.
- **Error Handling & Observability:** Comprehensive logging, error categorization, detection alerts.
