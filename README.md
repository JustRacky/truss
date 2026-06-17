# Truss

**AI proposals for trade contractors.** Turn messy job notes into polished, priced, client-ready proposals in seconds — then manage the estimate, the client, the deposit, and the close, all in one place.

Built for plumbers, electricians, remodelers, GCs, and every trade that lives or dies by winning the next bid.

---

## What it does

Paste a voice-memo transcript, a few bullet points, or a scattered text dump. Truss reads the chaos and writes a confident, professional proposal — scope, pricing, timeline, terms, and a pre-send checklist flagging anything you should double-check before it goes out.

But it's more than a writer. Truss is a full quoting-to-payment toolkit:

- **📝 AI proposal generator** — raw notes → a complete, branded proposal, streamed live.
- **🧮 Interactive estimate builder** — editable line-item table with live subtotal, markup, tax, and deposit. One click to **auto-fill line items from your notes** with AI.
- **📕 Price book** — save your common materials and labor once; drop them into any estimate instantly.
- **👥 Client CRM** — a directory built automatically from your proposals, with lifetime value, win rate, and contact info per client.
- **🧾 Invoicing & deposits** — generate a deposit or final invoice from any accepted job; track collected vs. outstanding.
- **📷 Job photos** — attach site photos that appear in the proposal and the client view.
- **🔗 Shareable client link** — send a clean, branded page where the client reviews the quote, **e-signs, and accepts** — no login required for them.
- **📊 Pipeline dashboard** — win rate, revenue won, pipeline value, a monthly trend, and a follow-up queue so quotes never go cold.
- **🌗 Light / dark mode**, PDF & Word export, proposal status tracking, auto-numbering, and search.

---

## Tech

- **Single HTML file** — no build step, no framework, no dependencies to install.
- **Vanilla JS + CSS**, with Google Fonts (Syne + DM Sans) and Tabler Icons via CDN.
- **DeepSeek API** (OpenAI-compatible) for generation, called directly from the browser with SSE streaming.
- **localStorage** for all persistence — accounts, proposals, estimates, price book, invoices, clients, and settings.

> Auth and subscriptions are currently **mocked** (clearly marked with `// TODO` comments) and ready to be swapped for **Supabase** (auth/data) and **Stripe** (payments).

---

## Run it locally

It's just a static file. Either:

**Open directly** — double-click `index.html`.

**Or serve it** (recommended, avoids any file:// quirks):
```bash
python server.py
```
Then visit http://localhost:3456

---

## Using the app

1. Sign up (mock account, stored in your browser).
2. Fill in your contractor profile — rates, terms, license, warranty. Truss uses this in every proposal.
3. **Add your DeepSeek API key** in Settings (⚙️). The app never ships with a key — each user enters their own, and it's stored only in their own browser.
4. Paste job notes → **Generate**.

Get a DeepSeek API key at https://platform.deepseek.com

---

## Deployment

Because it's a single static file, Truss hosts anywhere. This repo is set up for **GitHub Pages** — `index.html` at the root is served automatically. Any static host (Cloudflare Pages, Surge, tiiny.host) works too.

---

## Roadmap

- [ ] Supabase auth + cloud data sync (replace the mock auth + localStorage)
- [ ] Stripe checkout for Pro / Business plans and a real "Pay deposit" button
- [ ] Move the AI call server-side so the API key never touches the browser
- [ ] "Viewed" tracking on shared client links
- [ ] Email notifications on proposal acceptance

---

## Pricing (planned)

| Plan | Price | For |
|------|-------|-----|
| Starter | Free | 3 proposals/month |
| Pro | $39/mo | Unlimited proposals, Word export, tiers, custom branding — **10-day free trial** |
| Business | $89/mo | Team members, white-label, analytics |

---

## License

All rights reserved. © 2026 Truss.
