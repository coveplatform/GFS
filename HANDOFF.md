# GFS Fire & Electrical Services — Rebuild Handoff

Rebuilt from **https://www.gfsvic.com.au/** (a dated, thin 2016-era site) into a fast,
mobile-first marketing site. Built from the config-driven template (`template/configs/gfs.json`).

**Output:** `gfs-fire-electrical/` → `index.html` + 4 sub-pages + `styles.css` + `images/`. Opens by double-clicking; no build step.

## Site structure (hub + spokes — 5 pages)
Because GFS is a B2B contractor with two divisions, a portfolio and hiring needs, it's built as a
home "hub" plus deeper pages (better for SEO and credibility than one long scroll):

| Page | Purpose / SEO target |
|---|---|
| `index.html` | Marketing hub — overview of both divisions, drives enquiries. |
| `fire.html` | Fire Services in depth — *"fire detection contractor Melbourne"*. |
| `electrical.html` | Electrical in depth — *"commercial electrical contractor Melbourne"*. |
| `projects.html` | Portfolio + client list (Anthem, Sora Skybar, BEG Ivanhoe…). |
| `team.html` | The 15-person team, using GFS's own Simpsons-character avatars from their site. |
| `careers.html` | Job applications (distinct audience). Linked in the footer. |

**Team page note:** the Simpsons avatars are GFS's own (pulled from their existing About page) — Wayne (Director) = Chief Wiggum, David = Homer, etc. Names/roles are taken from their site. Confirm the roles and the spelling of each name with the client, and they can swap any avatar for a real headshot by dropping a file into `template/assets/gfs/` and rebuilding.

The enquiry form lives on the home page (`index.html#book`); every sub-page's CTAs point to it,
so there's one place to maintain. Top nav: Home · Fire · Electrical · Projects · About · Contact.

### Template change that made this possible
The generator now supports **optional multi-page** output (`template/page.template.html` + a small
section engine in `build.ps1`), driven by `nav[]` and `pages[]` arrays in the config. It's fully
backward-compatible — configs without those arrays (e.g. the plumber demo) still build a single page.

---

## What this business is
A B2B **fire & electrical contractor** in Hallam, VIC, selling to **building contractors** (not consumers).
So the site is framed around capability, certification and project delivery — CTAs are "Request a Quote /
Discuss your project", not "Book now". Social proof uses their real clients and projects rather than
invented star reviews.

## Content I extracted and kept (real, from their site)
- **Name / tagline:** GFS Fire & Electrical Services — "specialists in the electrical contracting industry".
- **History:** Fire detection side **established 1997**; electrical division added **April 2007**.
- **Services:** automatic fire detection & alarm, EWIS, evacuation systems, VESDA; electrical light & power,
  security, fire, TV, data & phone; energy-efficiency advice; **in-house AutoCAD design**; **completion
  certificates & inspection services**; Australian Standards advice.
- **Phone:** (03) 8786 3742 · **Mobile:** 0419 366 226.
- **Address:** Factory 4, 19 Rimfire Drive, Hallam VIC 3803 (Postal: PO Box 313, Beaconsfield 3806).
- **Clients (used in "Trusted By"):** Hamilton Marino, Buxton Construction, Trenerry Property, Sora Interiors, Skybar Melbourne.
- **Projects (used as project cards):** Anthem, Sora Skybar, BEG Ivanhoe, IA10 Wellness Beauty, Craftworks.
- **Vision statement** (used as the pull-quote) — taken verbatim from their About page.

## What I cleaned / wrote (silently fixed)
- **Stale copyright "© 2016"** → footer now auto-shows the current year via JS.
- **Thin / placeholder pages** → wrote a credible About section and FAQ from the known facts (founded 1997,
  electrical from 2007, philosophy of "structured, managed growth", certification on completion).
- **No foreign-client artifacts** were found in the scraped copy (clean on that front).
- Reframed consumer-trade template language ("Book a Service", suburb "service areas") into B2B language
  (Request a Quote, "where we work across greater Melbourne").

---

## ⚠️ CONFIRM before going live
1. **Email address** — the site's email is obfuscated, so I used a sensible default **`info@gfsvic.com.au`**.
   Replace with the real address (likely `info@`, `admin@` or division-specific fire/electrical inboxes).
2. **Opening hours** — none published; I used a sensible default **Mon–Fri 7:00am–4:30pm / Sat–Sun by
   appointment**. Confirm or correct in the config.
3. **Web3Forms key** — the enquiry form is wired to Web3Forms but the key is a placeholder
   (`YOUR_WEB3FORMS_ACCESS_KEY`). Get a free key at web3forms.com and paste it into `book.web3formsKey`,
   then rebuild — until then the form shows a "not connected yet — call us" message instead of failing.
4. **Project card scope wording** — descriptions for Anthem / Sora Skybar / BEG Ivanhoe are inferred from
   their projects gallery. Confirm the scope text, or swap for real client testimonial quotes if GFS can
   supply them (set `stars` 1–5 in the config to show a rating row).
5. **Images** — now using **GFS's own real assets**, pulled from their existing site:
   - Logo: their actual logo (black background knocked out to transparent for the dark header/footer).
   - Home hero = Anthem lighting fit-out · Why = the real GFS team + fleet photo · About = Sora Skybar.
   - Projects gallery = real photos of Anthem, Sora Skybar, BEG Ivanhoe, IA10 Wellness Beauty, Craftworks.
   - Sub-page hero photos: Electrical = Craftworks, Projects = Sora Skybar, Careers = the team photo.
   Originals are kept in `template/assets/gfs/_source/`. Swap any file in `template/assets/gfs/` and rebuild.
   (The earlier placeholder stock has been fully replaced.)
6. **Address format** — confirm "Factory 4, 19 Rimfire Drive" is how they want it shown (the map pin uses it).
7. **Missing trust items** not on the old site: **ABN, electrical licence number(s), accreditations/
   memberships**. Adding these (especially the licence number) materially boosts trust — supply them and
   I'll add a credentials line.
8. **Mobile number** (0419 366 226) isn't shown on the page yet — add it to the contact block if they want
   it public.

## How to make changes / rebuild
Edit `template/configs/gfs.json`, then from the `template/` folder run:
```
powershell -ExecutionPolicy Bypass -File build.ps1 -Config configs\gfs.json
```
It overwrites `gfs-fire-electrical/`. The script warns about any unfilled token.

## Deploy
Push `gfs-fire-electrical/` to GitHub → import to Vercel (Framework: **Other**, no build command), or drag
the folder onto Netlify / Cloudflare Pages. HTTPS and the embedded Google map work automatically.

_Site by Kris Engelhardt._
