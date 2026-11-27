## Richard B. Jamison Personal Website

- Project ID: `richardbjamison-website`
- Status: `active`
- Canonical local path: `/Users/richardjamison/Documents/Projects/RichardBJamisonPublichtml`
- Repo: `https://github.com/RichardBJamiosn/RichardBJamisonPublichtml.git`
- Branch: `main`
- Production URL: `https://richardbjamison.com`
- Deployment: GitHub Pages via `main` branch with `CNAME`

### Architecture and key files

- `index.html` — home page
- `marketing.html` — biography / marketing page
- `music.html` — music page
- `rbj-portfolio.html` — portfolio page
- `css/music-redesign.css` — music page styling
- `js/` — legacy scripts; `music.html` currently uses inline behavior for the track section

### Run / verify

- Static site; open files directly or serve locally from the repo root:
  - `python3 -m http.server 8000`
- Quick verify:
  - `curl -I https://richardbjamison.com/music.html`
  - Inspect `music.html` for the expected section state

### External services and credentials

- GitHub repository under `RichardBJamiosn`
- GitHub Pages serves `richardbjamison.com`
- GA4 tag present in page HTML; no secrets stored in repo

### Safety constraints

- Preserve existing static asset paths and filenames unless a deployment change requires otherwise
- Confirm live GitHub Pages behavior before changing navigation or page-level interactions
- Do not remove analytics or `CNAME` without explicit instruction

### Known-good verification

- `2026-07-03`: pushed commit `43f1aed` to `main`; GitHub Pages build `1077385644` completed successfully
- `2026-07-03`: live `https://richardbjamison.com/music.html` returns the updated `Discography hidden on this page` markup

### Open work

1. Keep project registry aligned with this canonical path and ID
2. Add any future page-level behavior changes here before push/deploy

### Last material update

- `2026-07-03` — `CODEX` — created project handoff, disabled the music-page discography accordion, pushed `43f1aed`, and verified live GitHub Pages output

### 2026-11-27 — REEVE (Claude), Richard approved ("make those changes perm")
- Live on GitHub Pages: commits 09581c6 (homepage), 8cd137d (bio), 9d3e88f (portfolio), 363fb77 (bio address).
- Homepage: original video + baked signature/sign kept. The painted words are SVG links in video pixels; a 192-frame TRACK array follows the sign's sway; warm hover glow; Veo strip trimmed (stage 1280x664); same sign on phones (old mobile text menu removed).
- Biography: Keyholder Sites (2026 – Present) is the active founder role, with Reservation Relief, Open Source Barware, Open Source Food Trucking under it. Impulse by Design / Resonant closed out 2011 – 2026. osfoodtrucking.com address held back until it has images.
- Portfolio: Keyholder Sites and Reservation Relief cards first (img/keyholder-card.jpg, img/rr-card.jpg); nav order updated.
- Lab synced to the repo. Repo is the deploy source.
