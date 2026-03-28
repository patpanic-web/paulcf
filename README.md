# cryptorecherche.com Decision Support System

## Project Overview

This project aims to address decision paralysis due to information overload from a paid investment advice subscription (cryptorecherche.com). The system will automatically extract and summarize investment advice, providing clear buy/sell/hold signals with reasoning.

## Problem Statement

User pays for investment advice but lacks time to read all communications, resulting in missed opportunities and poor investment decisions.

## Solution Summary

- **Stealth Browser Automation**: AI-controlled stealth browser (undetected-chromium) on personal computer
- **Progressive Extraction**: Initial full sync (~1 month) followed by incremental updates every 48 hours
- **Zero-Detection Risk**: <1% detection probability through human-like behavior and residential IP
- **Content Processing**: Articles, PDFs, and video transcripts analyzed by AI
- **Dashboard Delivery**: Clear signals with confidence levels via Telegram/Email

## Architecture

See detailed technical architecture in [`architecture.md`](architecture.md).

## Current Status

- **Phase**: 1-Analysis (Complete)
- **Next Step**: Architecture Design (Phase 3)
- **Key Decisions**:
  - Use personal computer for stealth browsing
  - Avoid scraping detection via undetected-chromium
  - Progressive sync strategy
  - AI processing pipeline for signal generation

## Artifacts

- [Problem Solving Notes](.a0proj/_bmad-output/planning-artifacts/problem-solving-2026-03-27.md)
- [Project Synthesis](.a0proj/_bmad-output/planning-artifacts/project-synthesis-2026-03-27.md)
- [Architecture Document](.a0proj/_bmad-output/planning-artifacts/architecture.md) (in progress)
- [BMAD State](.a0proj/instructions/02-bmad-state.md)

## Setup

1. Clone repository
2. Install dependencies
3. Configure credentials
4. Run initial sync

**Note**: This is a BMAD-managed project using Agent Zero framework.
