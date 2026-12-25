# Who's There (Known Visitor)
Consent-aware website visitor identification, served at airecommend.ai/whosthere.
Cloudflare Worker + D1. `worker.js` is the deployable bundle (landing page inlined). `src/` holds the readable sources; `build.py` bundles them.
Deploy: `npx wrangler deploy` from this folder (Workers Builds runs this automatically).

## Paid plans
The free period is off until the database's `settings` table has `k='trial'`, `v='<days>|<ISO start date>'`, for example `14|2026-12-26T00:00:00Z`. Delete that row to turn it off.
Our own sites need `sites.plan_cs='house'` first. Stripe payments arrive through the `content-studio` worker (repo `workers`), which writes the `paid` table.
