# GreenNest — Nigeria's Trusted Property Marketplace

A clean, trust-first real estate website for the Nigerian market, built as a **single self-contained HTML file** (inline CSS + JS, no build step, no dependencies). Includes role-based sign-in for **buyers, sellers and admins**.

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

## 🔐 Accounts, sign-in & dashboards

Role-based access, modelled on how Zillow, Airbnb, Rightmove and Nigeria Property Centre do it:

| Role | What they get |
|---|---|
| **Buyer** | The public site: browse, save ♥ properties, book free inspections |
| **Seller / Agent** | Sign-up → seller dashboard: add listings, edit **price**, status (Published / Under Offer / Hidden), description & contact number, with price history and comparable-price hints |
| **Admin** | Platform panel: approve new listings, verify documents, feature properties, manage & deactivate accounts, full audit log |

- Sign in / sign up from the header; **sessions persist** via "Remember me"
- New seller listings stay **Pending review** until an admin approves (Zillow / NPC verification pattern)
- Buyers can upgrade to sellers any time — "Switch to selling" (Zillow professional-account pattern)
- Password rules follow Realtor.com's policy (8+ chars, upper/lower/number/symbol) with a live checklist; passwords are SHA-256 hashed in-browser

**Demo accounts** (or create your own):

| Role | Email | Password |
|---|---|---|
| Admin | `admin@greennest.ng` | `Admin@2026` |
| Seller | `tunde@greennest.ng` | `Seller@2026` |
| Buyer | `chidi@gmail.com` | `Buyer@2026` |

> ⚠️ Static demo: accounts, sessions and edits are stored in the browser's localStorage only. Real authentication requires a backend.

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
| Demo accounts & password rules | `DEMO` + `PW_RULES` in the v2 script block |
| Accounts / sessions / listings storage | localStorage keys `gn_users_v1`, `gn_session_v1`, `gn_listings_v1`, `gn_audit_v1` |
| Listings data (name, price, area, docs, agent) | `DEFAULT_LISTINGS` array in the `<script>` block |
| Phone / WhatsApp numbers (`+234 700 000 0000`) | search for `2347000000000` and replace |
| Brand name & colours | `<title>`, logo markup, `:root` CSS variables |
| Market stats & sources | "Market insights" section + footer disclaimer |

Listings, agents, prices and the "13,400+ listings" style counters are **sample data** for preview. Market statistics are real and cited in the footer.

## 📄 Structure

```
index.html   # the entire website (HTML + CSS + JS inline)
README.md
```
