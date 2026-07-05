# Roadmap

## Version History & Planned Releases

### v3.0.1 — Stable Baseline ✅ (Current)

**Tag:** `v3.0.1` | **Release:** 2026-07-05

- Monolithic standalone HTML dashboard
- Full listing workspace, health scoring, advisor, kanban, experiments
- Local storage and export (JSON, CSV, Word, PDF)
- Repository initialization with documentation

---

### v3.1.0 — Historical Intelligence

**Tag:** `v3.1.0` | **Target:** TBD

**Goals:**

- Automated snapshot capture on save/review
- Before/after diff views for content and performance metrics
- Trend charts (health, CTR, orders over time)
- Review cadence reminders and historical audit trail
- Modular file structure (`/js`, `/css`, `/data`)

**Key deliverables:**

- `storage.js` — snapshot engine
- `history.js` — timeline and comparison views
- `knowledgebase.json` — externalized KB data

---

### v3.2.0 — AI Recommendation Engine

**Tag:** `v3.2.0` | **Target:** TBD

**Goals:**

- Expanded `advisor_rules.json` with priority scoring
- Action sequencing (what to fix first, second, third)
- Listing similarity and pattern detection
- Confidence-weighted recommendation ranking
- Exportable action plans

**Key deliverables:**

- `advisor.js` — rule engine and scoring
- `analytics.js` — advanced metrics and benchmarks
- Integration with historical data from v3.1

---

### v4.0.0 — Multi-user / Cloud Version

**Tag:** `v4.0.0` | **Target:** TBD

**Goals:**

- Cloud-backed data sync (Supabase or similar)
- Multi-user access with roles
- Team kanban and assignment
- API integration with Etsy stats (where available)
- Audit log and version history

**Considerations:**

- Authentication and RLS policies
- Migration path from localStorage exports
- Offline-first fallback

---

## Refactor Milestone (Pre-v3.1)

Before v3.1 development, split the monolithic `index.html` into:

```
index.html
assets/css/
  dashboard.css
  kanban.css
  charts.css
assets/js/
  app.js
  dashboard.js
  listings.js
  analytics.js
  advisor.js
  exports.js
  storage.js
data/
  knowledgebase.json
  advisor_rules.json
```

This refactor does not change application behavior — it prepares the codebase for faster iteration.
