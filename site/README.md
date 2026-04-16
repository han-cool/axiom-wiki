# Axiom Wiki — Landing page

Static marketing landing page for Axiom Wiki. No build step, no dependencies beyond the browser.

## Run locally

From the repo root:

```bash
npx serve site          # or: python3 -m http.server --directory site 8080
```

Then open the printed URL.

## Files

| Path | Purpose |
|---|---|
| `index.html` | Semantic markup for nav, hero, social proof, features, CTA band, footer |
| `styles/tokens.css` | Design tokens as CSS custom properties (colors, type, spacing, radius, motion) |
| `styles/main.css` | Layout + component styles, responsive rules |
| `scripts/main.js` | Sticky-nav scroll state, mobile drawer, Esc-to-close |

## Deploy

The `site/` directory is fully static. Deploy targets:

- Any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3 + CloudFront)
- DevOps can point the build pipeline's "publish directory" at `site/` — no build command needed.

## Design tokens

`styles/tokens.css` is the single source of truth. Components reference CSS vars, never literals — change a token to rebrand.

## Analytics hooks

Primary CTAs carry `data-analytics-id` attributes:

- `hero-cta`
- `footer-cta`
- `nav-cta`
- `drawer-cta`

Wire tracking via a single delegated click listener on `document` — no markup changes needed.

## Accessibility

- Skip-to-content link visible on focus
- Semantic landmarks (`<header>`, `<main>`, `<footer>`, `<nav aria-label>`)
- One `h1`; `h2` per section; `h3` per card
- Visible focus ring on every interactive element (`:focus-visible`)
- `prefers-reduced-motion` disables transitions
- Mobile tap targets ≥ 44×44 px
- Drawer: `aria-expanded` on toggle, `Esc` closes, focus returns to trigger

## Known placeholders

The designer handed off with placeholder copy/imagery expected — swap when real content lands, no layout changes required:

- Hero illustration (currently a gradient tile with terminal text)
- Social-proof logos (currently monospace text chips)
- Feature icons (inline SVG stand-ins; can be replaced with brand icons)
- Headline/body copy (draft based on the product README — confirm with product before launch)
