# GreenNest — Nigeria's Trusted Property Marketplace

A clean, trust-first real estate website for the Nigerian market, built as a **single self-contained HTML file** (inline CSS + JS, no build step, no dependencies).

## ✨ Features

- **Search with tabs** — Buy / Rent / Shortlet / Land, with location, property type and per-tab budget filters (₦/yr, ₦/night, plot prices)
- **13 sample listings** across Lagos, Abuja, Port Harcourt and Ibadan with real Nigerian price ranges
- **Trust-first design** — "Verified" badges, documents-checked tags (C of O, Governor's Consent, Survey), ID-verified agent cards
- **Listing modal** — photo, facts, title documents, agent card, WhatsApp button and free inspection booking form
- **♥ Saved properties** — favourites persist in `localStorage`
- **Mortgage calculator** — Nigerian reality: ~33% income repayment cap, 18.5% default rate, 25% equity contribution
- **Market insights** — real sourced figures (Nigeria Property Centre index Nov 2026, Statista outlook)
- **Diaspora section** — live video tours, vetted lawyers, power-of-attorney support
- **Fully responsive** — clean layout from 375px phones to desktop, mobile drawer menu, WhatsApp float button

## 🚀 Run it

No build needed:

```bash
# option 1: just open it
open index.html          # or double-click the file

# option 2: serve it
python3 -m http.server 8000
# → http://localhost:8000
```

### GitHub Pages

Repo **Settings → Pages → Deploy from branch → main / root** — the site goes live at
`https://samuelolarotimi0-code.github.io/real-esate-/` within a minute or two.

## 🛠 Customise

Everything lives in `index.html`:

| What | Where |
|---|---|
| Listings data (name, price, area, docs, agent) | `const listings = [...]` in the `<script>` block |
| Phone / WhatsApp numbers (`+234 700 000 0000`) | search for `2347000000000` and replace |
| Brand name & colours | `<title>`, logo markup, `:root` CSS variables |
| Market stats & sources | "Market insights" section + footer disclaimer |

Listings, agents, prices and the "13,400+ listings" style counters are **sample data** for preview. Market statistics are real and cited in the footer.

## 📄 Structure

```
index.html   # the entire website (HTML + CSS + JS inline)
README.md
```
