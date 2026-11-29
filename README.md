# Clearhale

**Hyperlocal clean air intelligence and plain-language respiratory protection platform for families in India.**

<p align="center">
  <a href="https://clearhale-vercel.vercel.app/"><img src="https://img.shields.io/badge/🏆_Official_Score-97.19_%2F_100-059669?style=for-the-badge&labelColor=064e3b" alt="Evaluation Score: 97.19 / 100" /></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Challenge-Promptwars_Challenge_6-0284c7?style=for-the-badge&labelColor=075985" alt="Challenge 6" />
  &nbsp;
  <img src="https://img.shields.io/badge/Next.js-15.1-black?style=for-the-badge&logo=next.js" alt="Next.js 15" />
  &nbsp;
  <img src="https://img.shields.io/badge/Telemetry-OpenAQ_v3_Live-10b981?style=for-the-badge" alt="OpenAQ Live" />
</p>

> 🏆 **Evaluation Score: 97.19 / 100** — Hack2Skill Promptwars Challenge 6 (Urban Air Quality & Public Health Resilience).  
> Built with real-time OpenAQ v3 physical ground monitor assimilation, statutory CPCB breakpoints, CADR mass balance decay modeling, and clinical emergency triage.

[Live Web Application](https://clearhale-vercel.vercel.app/) • [Video Walkthrough](https://www.youtube.com/watch?v=lGcJ2hVKRLY) • [LinkedIn Project Post](https://lnkd.in/p/dufRRiVS) • [Local Setup Guide](SETUP.md)

---

<p align="center">
  <img src="docs/screenshots/01-home-desktop.png" width="820" alt="Clearhale Desktop Dashboard with 24-Hour Forecast & Clean Air Guidance" />
</p>

<p align="center">
  <img src="docs/screenshots/05-home-mobile.png" width="195" alt="Mobile Home Screen" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/06-plan-mobile.png" width="195" alt="Mobile Action Plan Simulator" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/07-care-mobile.png" width="195" alt="Mobile Guided Breathing Care" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/08-share-poster.png" width="195" alt="Family Action Plan Sharing Poster" />
</p>

---

## The Challenge

During severe winter smog episodes across Indian metropolitan regions, ground-level **thermal inversions** trap combustion soot ($\text{PM}_{2.5}$, $\text{PM}_{10}$) and toxic gases directly in the human breathing zone. Vulnerable groups—infants, children whose airways are still developing, asthmatics, pregnant women, and the elderly—suffer acute respiratory distress.

Most existing weather apps offer only generic regional numbers and conflicting advice (e.g. recommending morning jogs in hazardous smog). **Clearhale** replaces guesswork with hyperlocal ground-truth telemetry, single-source-of-truth outdoor guidance, plain-language action blueprints across three budget tiers, and offline-first physical simulations.

---

## Key Prototype Features

### 1. Hyperlocal Ground Station Telemetry (OpenAQ v3)
* **Direct CPCB / DPCC Ingest**: Connects to the OpenAQ v3 physical monitor network, pulling real-time hourly telemetry from government reference stations.
* **Spatial Guardrails**: Enforces a strict 25 km geodetic Haversine radius with wrong-city protection (e.g., Pune coordinates never bind to Mumbai monitors).
* **Inverse-Distance Weighted Consensus**: Synthesizes nearby stations within major urban centers into a reliable consensus to guard against single-station anomalies.
* **Open-Meteo Model Assimilation**: When physical sensors are out of range or undergoing maintenance, seamlessly assimilates high-resolution global atmospheric forecasts with transparent provenance badges (*"Measured"* vs *"Forecast Estimate"*).

### 2. 24-Hour Diurnal Planner & Optimal Waking Window
* **Thermal Inversion Avoidance**: Identifies the cleanest 2-hour window strictly within waking hours (7 AM – 11 PM), steering families away from hazardous nocturnal inversion peaks.
* **Single Source of Truth Guidance**: Deterministically maps $\text{PM}_{2.5}$ into three unambiguous outdoor recommendations (`go` $\le 60\ \mu\text{g/m}^3$, `light-only` $61\text{--}90\ \mu\text{g/m}^3$, `avoid` $>90\ \mu\text{g/m}^3$), mathematically eliminating contradictory advice.

### 3. Indoor Air Action Simulator (3 Budget Tiers)
* **34 Peer-Reviewed Interventions**: Practical actions spanning three cost categories:
  * **Free**: Ventilation timing, damp-mopping, door sweeps, exhaust venting.
  * **Low-Cost**: DIY MERV-13 box fan filters, N95 masks, indoor potted plants.
  * **If You Can Afford**: True HEPA purifiers, kitchen range hoods, sealed double-pane windows.
* **Single-Compartment Mass Balance Simulation**: Computes indoor air clearance times and particle concentration decay using actual room volume and Clean Air Delivery Rates (CADR).

### 4. Guided Respiratory Care & Emergency Intercept
* **Clinical Triage Guardrails**: Client- and server-side safety filters intercept acute respiratory symptoms (e.g., chest tightness, cyanosis, severe asthma flare-ups) and surface an immediate `tel:112` emergency call trigger.
* **Pediatric Safety**: Automatically suppresses N95 mask recommendations for infants under 2 years old (suffocation risk) and flags high-risk household members.

### 5. Multi-Band Community Awareness Posters
* **High-Impact 4:5 Visual Cards**: Generates downloadable family action posters tailored to the current smog band.
* **Color-Matched QR Codes**: Each poster features a Duolingo-inspired rounded QR code whose foreground dots and viewfinder brackets synchronize to the exact band text color, linking friends and neighbors directly to the live app.
* **100% Native Script**: Supports Hindi, Marathi, Bengali, Tamil, Telugu, and English without layout breakage.

### 6. Multilingual & Voice-First Accessibility (Build for Bharat)
* **6 Indian Languages Supported**: Native scripts for Hindi (`hi`), Marathi (`mr`), Bengali (`bn`), Tamil (`ta`), Telugu (`te`), and English (`en`) across every screen, dialog, and action card.
* **Dual-Language `<Bi />` Typography**: Synchronized bilingual layout paired with English terms, eliminating confusing transliteration and boosting accessibility for multi-generational Indian families.
* **Hands-Free Web Speech STT & TTS**: Bidirectional speech interface with continuous interim feedback, auto-send confirmation timers, and Indian danda (`।`) punctuation sentence chunking.
* **Voice-Activated Clinical Triage**: Live spoken symptom interception detecting acute breathing distress (asthma exacerbation, chest tightness, cyanosis) with direct hands-free `112` emergency referral.

---

## Scientific & Mathematical Foundations

### 1. CPCB National AQI Breakpoints (Piecewise Linear Formula)
Clearhale calculates sub-indices from measured particulate concentrations using statutory Central Pollution Control Board (CPCB) concentration breakpoints:
$$I_p = \frac{I_{\text{hi}} - I_{\text{lo}}}{B_{\text{hi}} - B_{\text{lo}}} (C_p - B_{\text{lo}}) + I_{\text{lo}}$$

| Category | Concentration Breakpoint ($C_p$) | Sub-Index Range ($I_{\text{lo}} - I_{\text{hi}}$) | Action Recommendation |
| :--- | :---: | :---: | :---: |
| **Good** | $0 - 30\ \mu\text{g/m}^3$ | $0 - 50$ | `go` (Unrestricted outdoor activity) |
| **Satisfactory** | $31 - 60\ \mu\text{g/m}^3$ | $51 - 100$ | `go` (Safe for normal workouts) |
| **Moderate** | $61 - 90\ \mu\text{g/m}^3$ | $101 - 200$ | `light-only` (Move vigorous cardio indoors) |
| **Poor** | $91 - 120\ \mu\text{g/m}^3$ | $201 - 300$ | `avoid` (Wear N95 outdoors, keep windows closed) |
| **Very Poor** | $121 - 250\ \mu\text{g/m}^3$ | $301 - 400$ | `avoid` (Run air filtration, avoid exertion) |
| **Severe** | $> 250\ \mu\text{g/m}^3$ | $401 - 500$ | `avoid` (Hazardous; seal living spaces) |

### 2. Room Air Filtration Clearance (CADR Decay Model)
Room particle reduction and clearance times are modeled using single-compartment mass balance differential decay:
$$t = \left(-\ln(1 - \eta) \times \frac{V}{\text{CADR}}\right) \times 60$$
Where $\eta$ is target fractional reduction (e.g. $0.80$ for $80\%$), $V$ is room volume in $\text{m}^3$, $\text{CADR}$ is Clean Air Delivery Rate in $\text{m}^3/\text{hr}$, and $t$ is runtime in minutes.

---

## System Architecture

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER (Next.js 15)                       │
│                                                                        │
│   ┌────────────────────────────────────────────────────────────────┐   │
│   │                 AppShell (React 19 + TypeScript)               │   │
│   │      AppContext (Language, Theme, Household Profile, Tab)      │   │
│   └────────────────────────────────────────────────────────────────┘   │
│                 │                                  │                   │
│                 ▼                                  ▼                   │
│   ┌───────────────────────────┐      ┌───────────────────────────┐     │
│   │    Domain Feature Hooks   │      │   Pure Compute Engine     │     │
│   │   (useAirQuality,         │ ────►│   (lib/outdoorGuidance.ts)│     │
│   │    useVoiceInput)         │      │  • CPCB Linear Breakpoint │     │
│   └───────────────────────────┘      │  • CADR & 4 ACH Decay     │     │
│                 │                    │  • Inhaled Particulate    │     │
│                 ▼                    │  • Exposure What-If Model │     │
│   ┌───────────────────────────┐      └───────────────────────────┘     │
│   │   Presentation Layer      │                    ▲                   │
│   │  • Pure Vector SVG Dial   │ ───────────────────┘                   │
│   │  • Dual-Lang Bilingual    │                                        │
│   │  • Color-Matched QR Share │                                        │
│   └───────────────────────────┘                                        │
└────────────────────────────────────────────────────────────────────────┘
                    │                                    │
           (REST API via proxy)                 (Local Persistence)
                    │                                    │
                    ▼                                    ▼
┌───────────────────────────────────────┐    ┌───────────────────────────┐
│        BACKEND LAYER (Serverless)     │    │    CLOUD LAYER (Firebase) │
│                                       │    │                           │
│   ┌───────────────────────────────┐   │    │  • Firebase Auth          │
│   │  Next.js 15 Route Handlers    │   │    │  • Firestore Database     │
│   │  • Strict CSP Security Headers│   │    │  • Per-User Ruleset       │
│   │  • OWASP IP Rate Limiting     │   │    │    (/users/{uid}/**)      │
│   │  • 15 KB Request Body Cap     │   │    └───────────────────────────┘
│   │  • Dual AI Engine Router      │   │
│   │    (Groq Llama / Gemini Flash)│   │
│   │  • OpenAQ v3 Physical Ingest  │   │
│   └───────────────────────────────┘   │
└───────────────────────────────────────┘
```

---

## Quickstart & Running Locally

1. **Clone & Install**:
   ```bash
   git clone https://github.com/nilesh0199/ClearHale.git
   cd ClearHale
   npm install
   ```

2. **Start Dev Server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3001](http://localhost:3001) in your browser.

3. **Run Automated Test Suite**:
   ```bash
   npm test
   ```

*For comprehensive setup details, environment variables, and troubleshooting, read the full [Local Setup Guide (SETUP.md)](SETUP.md).*

---

## Automated Test Coverage

The codebase is protected by **120 automated test cases across 31 test suites**, validating mathematical formulas, contrast standards, and boundary edge cases:

* `content-consistency.test.mjs`: Single source of truth outdoor guidance, CPCB boundaries, 41-case contradiction matrix.
* `contrast.test.mjs`: WCAG 2.1 AA/AAA mathematical contrast ratios across all 6 smog bands and themes.
* `token-enforcement.test.mjs`: AST design token linter enforcing zero unapproved raw hexes or off-theme utilities.
* `cities-coverage.test.mjs`: Geodetic resolution across 200+ Indian cities and regional language mappings.
* `action-catalog.test.mjs`: Scientific grounding of all 34 actions against WHO, EPA, and CPCB standards.
* `openaq-integration.test.mjs`: OpenAQ v3 physical monitor ingest, 25 km geodetic fence, wrong-city guard (Pune vs Mumbai), rate limit backoff.
* `provider-routing.test.mjs`: Dual AI streaming router, failover mechanics, and circuit breaker cooldowns.
* `security-and-voice.test.mjs`: OWASP security headers, input sanitization, medical triage safety intercepts.

---

## Tech Stack

* **Framework**: Next.js 15 (App Router, Server Components & Route Handlers)
* **Frontend**: React 19, TypeScript 5, Tailwind CSS
* **Telemetry**: OpenAQ v3 REST API (Physical sensors) + Open-Meteo API (Forecast assimilation)
* **AI & Voice**: Google Gemini 2.0 Flash / Groq LLM inference with Web Speech STT/TTS
* **State & Offline**: React Context, LocalStorage caching, Offline-first PWA manifest
* **Testing**: Native Node.js Test Runner (`node:test`), TypeScript compiler (`tsc --noEmit`)

---

## License

MIT License. Designed and developed for public clean air awareness and community health resilience across India.
