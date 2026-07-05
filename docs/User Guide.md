# User Guide

## 764ONE Listing Intelligence System v3.0.1

### Getting Started

1. Open `index.html` in your browser.
2. The dashboard loads with one sample listing (*One People, One Spirit*).
3. Use **Save** after making changes — data is stored in your browser only.
4. Use **Load** to restore the last saved session.

### Navigation

| Screen | Purpose |
|--------|---------|
| Dashboard | Shop-wide overview, advisor alerts, priorities |
| Listing Workspace | Deep-dive on a single listing |
| Action Center | Kanban view of all open tasks |
| Experiments | Track A/B tests and hypotheses |
| Analytics | CTR and health distribution tables |
| Knowledge Base | Search optimization concepts |

### Listing Workspace Tabs

**Overview** — Name, collection, status, priority, review date, price, URL, analyst summary, and health score breakdown.

**Performance** — Enter impressions, clicks, spend, orders, revenue, and favorites. CTR, CPC, conversion rate, and ROAS are calculated automatically.

**Content** — Rate each category 1–5 with evidence and recommendations:
- Hero Image, Mockups, Title, SEO, Description, Trust, Pricing, Brand Alignment

**Optimization** — Add root-cause rows linking issues to evidence and recommended fixes. Severity, impact, effort, and status drive the Action Center kanban.

**History** — Log review dates, changes, before/after snapshots.

### Toolbar Actions

| Button | Action |
|--------|--------|
| Save | Persist to browser localStorage |
| Load | Restore from localStorage |
| Add Listing | Create a new blank listing |
| Duplicate | Copy the current listing |
| CSV | Export listing summary spreadsheet |
| JSON | Full data backup |
| Word | Formatted report document |
| PDF | PDF export of the main panel |
| Delete | Remove current listing (minimum one kept) |

### Health Score Interpretation

| Score | Label |
|-------|-------|
| 90+ | Excellent |
| 80–89 | Strong |
| 70–79 | Good |
| 60–69 | Needs Improvement |
| Below 60 | High Priority |
| No data | Not scored |

### AI Advisor

The advisor runs declarative rules against your listings and surfaces alerts on the dashboard. Examples:

- Low CTR with sufficient impressions
- Clicks without sales (conversion audit needed)
- Strong CTR (observe and replicate)
- Low trust score with real traffic
- Overdue review dates
- Experiments past review date

### Tips

- Enter at least 100 impressions before performance scoring becomes meaningful.
- Connect every optimization row to evidence — avoid generic checklists.
- Use experiments to document hypotheses before making listing changes.
- Export JSON regularly as a backup (localStorage can be cleared by the browser).
