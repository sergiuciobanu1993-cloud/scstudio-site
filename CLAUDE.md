# SCStudio site: working notes

Single-page marketing site for SCStudio, a UK creative studio selling 3D animated video episodes and web design/development.

## Deploy
- GitHub: `sergiuciobanu1993-cloud/scstudio-site` (public, `main`).
- Railway: project `scstudio-site`, service `scstudio-web`, https://scstudio-web-production.up.railway.app.
- Every push to `main` deploys automatically. Commit small, verify before pushing.

## Structure
- `index.html`: the whole site (inline CSS and JS, one page).
- `assets/three.min.js`: Three.js r157, served locally (the CDN is blocked in some sandboxes).
- `assets/system.css`, `assets/system.js`, `assets/motion/`, `assets/backgrounds/`: design-taste-frontend kit files.
- `moldovarp-preview.jpg`: real screenshot of moldovarp.md (FiveM portal), used as the web work visual.
- `spider.glb`: unused 3D model, kept in repo.
- `shots/`: screenshots from `shoot.mjs` for review.

## Sections (in order)
1. Hero: h1, lead, CTA, facts, 3D SC sphere (Three.js canvas `#sc-canvas`).
2. Services: two cards (3D animated episodes, web design).
3. Work, video: three TikTok cards with 3D tilt and shine on hover.
4. Work, web: moldovarp.md browser mockup and tech tags.
5. Process: Brief, Draft, Delivery (SVG icons).
6. Pricing: three tiers, featured combo card.
7. Footer: contact and links.

Nav is a fixed header that turns into a floating pill after 60px of scroll.

## Design rules
- Palette: bg `#f8f7f5`, surface `#eeebe5`, ink `#0d0c0b`, accent `#c8481a`.
- Fonts: Instrument Serif (display), DM Sans (text).
- Buttons: two styles only, `btn--primary` and `btn--secondary`.
- Mobile (390px) must not overlap text with the 3D canvas.
- Every card visual must render, never an empty box.
- Copy: short, plain English, no em dashes in body copy.
- Contact email on the site: sergiuciobanu1993@gmail.com.

## Known open items
- Gate checks (`gate.mjs`, `consistency.mjs`) time out in cloud sandboxes; use `shoot.mjs` for screenshots.
- Verify the 3D tilt and nav pill on the live URL, since headless screenshots do not scroll.
- TikTok embeds are not used (moldovarp.md blocks iframes); cards link out instead.
