# Architecture

## Overview

764ONE Listing Intelligence System (LIS) is a **client-only** single-page application. All logic runs in the browser; there is no backend, API, or database server in v3.0.1.

```
┌─────────────────────────────────────────────────┐
│                   Browser                       │
│  ┌───────────┐  ┌──────────┐  ┌────────────┐  │
│  │ index.html│  │localStorage│  │ File Export│  │
│  │ (UI+Logic)│◄─┤ lis764onev3│  │ JSON/CSV/  │  │
│  └───────────┘  └──────────┘  │ Word/PDF   │  │
│                                 └────────────┘  │
└─────────────────────────────────────────────────┘
```

## v3.0.1 — Monolithic Structure

Current release bundles HTML, CSS, and JavaScript in a single `index.html` (~35 KB). External dependency:

- **html2pdf.js** (CDN) — PDF export

### Data Model

```javascript
{
  listings: [ Listing ],
  current: 0,           // active listing index
  experiments: [ Experiment ]
}
```

**Listing** fields: name, collection, status, priority, nextReview, price, discount, url, summary, performance metrics (impressions, clicks, spend, orders, revenue, favorites), content scores (8 categories), planner rows, history rows.

### Core Modules (inline)

| Module | Responsibility |
|--------|----------------|
| Health Engine | Weighted score from performance, content, SEO, trust, brand, optimization |
| Advisor | Declarative `ADVISOR_RULES` table — test functions + messages |
| Renderers | Dashboard, workspace, kanban, experiments, analytics, KB |
| Storage | `saveLocal()` / `loadLocal()` via localStorage |
| Exports | JSON, CSV, Word, PDF download helpers |

### Health Score Algorithm

```
total = Σ (categoryScore × weight)
```

| Category | Weight | Source |
|----------|--------|--------|
| Performance | 30% | CTR + conversion (neutral 50 if insufficient data) |
| Content | 20% | Avg of Hero, Mockups, Title, Description, Pricing (1–5 → 0–100) |
| SEO | 15% | SEO content score |
| Trust | 15% | Trust content score |
| Brand Alignment | 10% | Brand content score |
| Optimization Progress | 10% | % of planner rows marked Done |

### UI Layout

- **Grid sidebar** (250px) + main content area
- **Screens** toggled via `.screen.active`
- **Tabs** within Listing Workspace via `.tab.active`
- **Responsive** — collapses to single column below 1000px

## Planned Modular Architecture (v3.1+)

```
index.html              # Shell + script tags
assets/css/             # Extracted stylesheets
assets/js/
  app.js                # Init, navigation, event wiring
  dashboard.js          # Dashboard renderers + charts
  listings.js           # Listing CRUD, workspace, health engine
  analytics.js          # Analytics tables and future trend charts
  advisor.js            # Rule engine (from ADVISOR_RULES)
  exports.js            # CSV, JSON, Word, PDF
  storage.js            # localStorage + future snapshot engine
data/
  knowledgebase.json    # KB entries (currently inline `kb` object)
  advisor_rules.json    # Rules (currently inline ADVISOR_RULES)
```

### Design Principles

1. **Standalone first** — must work by opening a file, no build required
2. **Evidence-based** — scores and recommendations require data, not assumptions
3. **Declarative rules** — advisor logic as data, not nested conditionals
4. **Progressive enhancement** — cloud/multi-user is v4, not v3

## Security & Privacy

- All data stays in the user's browser (v3.0.1)
- No telemetry or external API calls except html2pdf CDN
- JSON exports may contain shop metrics — treat as confidential

## Browser Compatibility

Tested targets: Chrome, Firefox, Safari, Edge (modern versions with ES6+ support).

Required APIs: `localStorage`, `Blob`, `URL.createObjectURL`, CSS Grid.
