# A2Z Live – Public Data

This repository contains only the public dashboard data consumed by the A2Z Live website and Android app.

- `data/dashboard.json`: latest published data.
- Source engine and credentials remain in the private `A2Z-Live` repository.
- Data freshness is section-specific. Check each section's `_meta.data_state` and `_meta.stale` fields before displaying it as current.
- News entries contain headlines and links to their publishers; this repository does not republish full articles.

Raw JSON endpoint:
`https://raw.githubusercontent.com/rajeshpalshetkar/A2Z-Live-Public/main/data/dashboard.json`
