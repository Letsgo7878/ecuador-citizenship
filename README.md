# Ecuador residency & citizenship consultancy — static site

Single-file static site. No build step, no dependencies. Push to the client's repo, connect Netlify, done.

## Deploy

1. Client creates the GitHub repo and Netlify account; add yourself as collaborator.
2. Push `index.html` and `netlify.toml` to the default branch.
3. In Netlify: **Add new site → Import an existing project**, pick the repo. Build command: none. Publish directory: `.`

The contact form uses **Netlify Forms** — it works automatically once deployed. Submissions land in the site dashboard under **Forms → consultation**. Tell the client to set up an email notification there, otherwise submissions sit unread. A honeypot field is already wired in for spam.

## Before launch — search for `REPLACE`

Every placeholder is marked with an HTML comment containing `REPLACE`. Run `grep -n REPLACE index.html` to find them all.

| What | Where | Current placeholder |
|---|---|---|
| Firm name | `<title>`, og tags, header, footer ×2 | `Andina Pathways` |
| Email | contact aside | `hello@example.com` |
| WhatsApp | contact aside, `wa.me` link | `+593 00 000 0000` |
| Pricing tiers | fees table | $4,000 / $3,500 / $3,000 / $2,500 |
| Disclaimer wording | footer | draft — have the client confirm |

## Notes on the content

- The copy deliberately frames this as **residency → naturalization over ~3 years**, not fast citizenship. If the client wants stronger claims, they should be the one to supply the exact wording and stand behind it.
- No specific dollar thresholds for visa qualification are quoted anywhere, because Ecuador pegs them to the unified basic salary and they move. The site says thresholds are confirmed at consultation.
- The footer states the firm is not a law firm. If the client *is* working through a licensed attorney or is one, that paragraph needs rewriting.
- The instalment schedule in the fees note (engagement / visa approval / naturalization filing) is a proposal — confirm it matches how the client actually bills.

## Design tokens

Navy `#143A5A`, deep navy `#0C2237`, blue `#2C6E9B`, wash `#F2F5F8`, brass `#C08A2E`, line `#D9E1E9`.
Type: Spectral (display), IBM Plex Sans (body), IBM Plex Mono (labels and figures), loaded from Google Fonts.

Responsive to mobile, keyboard focus visible, `prefers-reduced-motion` respected.
