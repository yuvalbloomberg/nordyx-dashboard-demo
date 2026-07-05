# Nordyx Dashboard — Journey-First Demo

A single-file interactive prototype of the redesigned Nordyx merchant dashboard, built around a **6-stage customer journey** (Surface → Guide → Convert → Optimize → Trust → Retain) instead of a flat app catalog.

**Live file:** `index.html` — no build step, no dependencies. Open it directly in a browser, or serve it with GitHub Pages (see below).

## Design principle

Every screen answers one question first: **"what should I do right now?"** — before showing any data, settings, or configuration. This governs every decision below.

## What's in the demo

- **Overview** — a clickable journey rail showing coverage per stage (Covered / Partial / Exposed), with a "Your Next Step" pointer to the highest-leverage gap. Clicking a stage reveals the apps inside it, in plain language, with install status.
- **App pages** — each of the 21 Nordyx apps has its own live storefront mockup, plain-language description, and a choice between a Recommended template, a Minimal template, or full manual customization (message, placement on a mini-map, visual style, frequency) — with live wording/language checks as you type.
- **Architect** — free-text rule composer ("show a free shipping banner when the cart is under $50") that matches the right app, guesses a sensible placement, and requires explicit approval before anything goes live.
- **Manage** — per-app rule list with plain-language rule text, live/paused toggles, version history with restore, and automatic duplicate-rule detection with one-click merge.
- **Conflict detection** — flags when two active apps would interrupt the shopper at the same time (e.g. an exit popup and a quiz popup) and lets the merchant set priority.
- **Nordyx Spy** — competitor teardown that turns findings into direct actions inside the merchant's own journey.
- **Experiments** — visual A/B testing with live before/after mockups and an editable challenger variant.
- **Analytics** — stage-by-stage performance, a factual (non-promissory) "cost of inaction" callout, and a benchmark against similar stores.
- **Safety** — pause everything, or set a global "one interruption at a time" experience budget.
- **Team & permissions** — Owner / Manager / Editor / Viewer roles for a single store's employees, with a live "preview as" switch that actually disables the corresponding actions.
- **My Stores** — a lightweight multi-client view (for a handful of stores, not full agency scale) with a read-only Store Detail summary for stores other than the user's own.
- **Settings** — organization, billing, Shopify connection, webhooks, and an uninstall/danger-zone section.

## Explicitly out of scope (by design, for now)

- Full agency-scale console (50+ stores, MRR/commission dashboards, client provisioning) — noted as a deliberate next phase, not built here.
- Real backend, real Shopify OAuth, real billing — all state lives in memory in the browser and resets on reload.

## Running it

```bash
# Just open it
open index.html

# Or serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publishing to GitHub Pages

1. Create a new repo on GitHub (e.g. `nordyx-dashboard-demo`), don't initialize it with a README.
2. From this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/nordyx-dashboard-demo.git
   git add -A
   git commit -m "Nordyx journey-first dashboard demo"
   git branch -M main
   git push -u origin main
   ```
3. In the repo's **Settings → Pages**, set source to the `main` branch, root folder. The demo will be live at `https://<your-username>.github.io/nordyx-dashboard-demo/`.

## Tech notes

- Vanilla HTML/CSS/JS, single file, no framework or build tool.
- All data (stages, apps, rules, team, stores) is defined in-memory in `<script>` and reset on page reload — this is a design/prototype artifact, not wired to Nordyx's real backend.
