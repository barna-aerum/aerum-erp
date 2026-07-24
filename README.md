# Aerum OS v0.1 — Clickable Prototype

A single-file clickable prototype of **Aerum OS**, a custom operating system for
Aerum — The Longevity Center (an Aerum-custom Pabau alternative).

- **Staff/Admin app**: dashboard, customers, resource calendar, check-in,
  treatments, services & protocols, sales, inventory, staff & KPI,
  devices & rooms, reports, integrations
- **Customer Portal**: home, booking, protocol, measurements, packages,
  shop, gift cards, payments & documents
- Health questionnaire with automatic contraindication / eligibility engine
- Live state transitions (check-in → treatment → package deduction, etc.)
- 11 guided demo flows (gold **Demo flows** button, top right)

Everything runs client-side from one HTML file. Demo data only — no backend,
no real integrations. Refreshing the page resets to the seeded demo state.

## Run locally

Open `index.html` in any browser. No build step, no dependencies.

## Deploy to Vercel

### Option A — via GitHub (recommended)
1. Create a new GitHub repository and push these files:
   ```bash
   git init
   git add .
   git commit -m "Aerum OS v0.1 prototype"
   git branch -M main
   git remote add origin https://github.com/<your-username>/aerum-os.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new), import the repository.
3. Framework preset: **Other**. No build command, no output directory
   (leave defaults). Deploy.

### Option B — Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

Vercel serves `index.html` at the root automatically. Every push to `main`
redeploys.

## Notes

- Consider protecting the deployment (Vercel → Settings → Deployment
  Protection) if you don't want the prototype public.
- The prototype is a planning/alignment artifact: state lives in memory and
  resets on reload by design.
