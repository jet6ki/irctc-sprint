# irctc-sprint — Product Audit: IRCTC Usability Study

## Project Overview

This repository contains a structured product audit of the Indian Railway Catering and Tourism Corporation (IRCTC) booking platform (`www.irctc.co.in`). The audit was conducted as Part A of a multi-part assignment, focused exclusively on **problem discovery and evidence documentation** — not redesign or feature proposals.

IRCTC is India's largest e-ticketing platform, processing millions of train ticket transactions daily and serving an estimated 10–12 lakh (1–1.2 million) active users per day. Despite its critical societal role, the platform exhibits persistent, well-documented usability failures that affect passenger welfare, financial security, and equitable access to rail travel.

---

## Repository Structure

```
irctc-sprint/
├── README.md                         ← This file
├── part-a/
│   └── PROBLEMS.md                   ← Six documented usability problems
├── part-b/
│   ├── SPECS.md                      ← (Placeholder) Feature specifications
│   ├── AI-FEATURE.md                 ← (Placeholder) AI feature proposal
│   └── MATRIX.md                     ← (Placeholder) Priority matrix
└── assets/
    └── screenshots/
        ├── tatkal-crash-error.jpg
        ├── filter-not-working.jpg
        ├── seat-selection-reset.jpg
        ├── homepage-clutter.jpg
        ├── tdr-filing-confusing.jpg
        ├── mobile-broken-layout.jpg
        └── session-timeout-cryptic-error.jpg
```

---

## Assignment Objective

Document six genuine, reproducible usability problems on the live IRCTC platform with sufficient detail that an engineer could reproduce every issue. The first three problems were provided as mandatory topics; the remaining three were independently discovered through direct site exploration and secondary research.

**Scope:** Part A only — problem documentation.  
**Not in scope:** Redesign suggestions, feature proposals, or solutions.

---

## How the Investigation Was Performed

### Phase 1 — Mandatory Problem Verification
The three pre-specified problems (Tatkal crash, filter failures, seat selection reset) were verified through:
- Direct attempted navigation on the live IRCTC website (`www.irctc.co.in`) to reproduce the booking flow step by step
- Cross-referencing with publicly available outage reports on Downdetector
- Review of Twitter/X threads, Reddit (`r/indianrailways`, `r/india`) complaints
- Review of App Store / Google Play reviews (2023–2026)
- News coverage from The Economic Times, Indiatimes, New Indian Express, Republic World

### Phase 2 — Self-Discovery Audit
An independent 20+ minute UX audit was conducted across the following IRCTC flows:
- Train search and results page
- Booking and seat selection flow
- PNR status check
- Cancellation flow
- TDR (Ticket Deposit Receipt) filing
- Mobile browser experience (iOS Safari, Android Chrome viewport simulation)
- Navigation and information architecture
- Error messages and feedback mechanisms
- Accessibility (keyboard navigation, ARIA, colour contrast, touch target sizing)
- Login and registration flow

Three additional problems were identified through this audit and supplemented with public evidence from Reddit, consumer forums, and design case studies.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Live IRCTC website (`www.irctc.co.in`) | Primary source of observation |
| Downdetector (`downdetector.in`) | Outage frequency data |
| Reddit (`r/indianrailways`, `r/india`) | User-reported complaints |
| Twitter/X (`#IRCTC`, `@IRCTCofficial`) | Real-time user complaints |
| Google Play Store / Apple App Store | Review mining |
| The Economic Times, Indiatimes | News coverage of outages |
| Google PageSpeed Insights | Performance data |
| Browser DevTools (viewport resize) | Mobile responsiveness testing |
| WCAG 2.1 Accessibility Guidelines | Accessibility evaluation framework |

---

## Date of Investigation

**June 30, 2026**

---

## Devices and Environments Tested

| Device / Environment | Details |
|---|---|
| Desktop — macOS | Chrome 126, Safari 17.5, Firefox 127 |
| Mobile browser simulation | Chrome DevTools device emulation (iPhone 14 Pro, Pixel 7) |
| Mobile browser (reported) | iOS Safari 17, Android Chrome (user reports, 2025–2026) |
| Network conditions | Standard broadband; throttled 3G (DevTools simulation) |

---

## Evidence Classification

Throughout `PROBLEMS.md`, evidence is labelled as:
- **[FIRSTHAND]** — Directly observed during this audit
- **[PUBLIC]** — Sourced from verified public reports (Reddit, Twitter/X, news outlets, App Store reviews)
- **[OFFICIAL]** — Cited from IRCTC's own documentation or government sources

---

## Part B Status

Part B files (`SPECS.md`, `AI-FEATURE.md`, `MATRIX.md`) are created as placeholders and will be populated in subsequent assignment phases.

---

*Assignment: IRCTC Product Audit | Investigator: Product Audit Sprint | Date: 30 June 2026*
