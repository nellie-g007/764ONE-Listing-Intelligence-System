# 764ONE Listing Intelligence System

**Version 3.0.1** — Stable Baseline

A standalone HTML application for Etsy listing audits, performance analysis, conversion optimization, and strategic decision support for the [764ONE](https://www.etsy.com/shop/764ONE) brand (*Wear Your Origin™*).

## Quick Start

1. Clone this repository or download `index.html`.
2. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).
3. No server, build step, or account required — all data is stored locally in your browser.

```bash
git clone https://github.com/nellie-g007/764ONE-Listing-Intelligence-System.git
open index.html
```

## Features (v3.0.1)

| Module | Description |
|--------|-------------|
| **Dashboard** | Shop health score, KPIs, listing leaderboard, AI advisor summary |
| **Listing Workspace** | Per-listing overview, performance metrics, content audit, optimization planner, history |
| **Action Center** | Kanban board for open optimization tasks |
| **Experiments** | A/B test and hypothesis tracker |
| **Analytics** | CTR comparison and health distribution |
| **Knowledge Base** | Searchable Etsy optimization reference |

### Health Score Weighting

| Category | Weight |
|----------|--------|
| Performance (CTR, conversion) | 30% |
| Content (hero, mockups, title, description, pricing) | 20% |
| SEO | 15% |
| Trust | 15% |
| Brand Alignment | 10% |
| Optimization Progress | 10% |

## Data & Exports

- **Save / Load** — Persists to browser `localStorage` (key: `lis764onev3`)
- **Export** — JSON backup, CSV summary, Word report, PDF report

## Project Structure

```
764ONE-Listing-Intelligence-System/
├── index.html          # v3.0.1 dashboard (monolithic baseline)
├── README.md
├── CHANGELOG.md
├── LICENSE
├── docs/
│   ├── User Guide.md
│   ├── Roadmap.md
│   └── Architecture.md
├── assets/
│   ├── css/            # Reserved for modular refactor
│   ├── js/
│   └── icons/
└── exports/            # Generated files (git-ignored)
```

## Version Tags

| Tag | Milestone |
|-----|-----------|
| `v3.0.1` | Stable Baseline (current) |
| `v3.1.0` | Historical Intelligence |
| `v3.2.0` | AI Recommendation Engine |
| `v4.0.0` | Multi-user / Cloud Version |

## Documentation

- [User Guide](docs/User%20Guide.md) — How to use the dashboard
- [Roadmap](docs/Roadmap.md) — Planned versions and features
- [Architecture](docs/Architecture.md) — Technical design and refactor plan

## License

Copyright © 2026 764ONE / Wear Your Origin™. See [LICENSE](LICENSE).
