# HK Collection — Anifa

Static website for HK Collection, a bespoke womenswear & bridal atelier by Anifa (Edmonton, AB).

## Structure
- `index.html` — home (gallery, custom-order, atelier, about, contact)
- `product.html` — bridal gown piece page
- `images/` — compressed WebP assets
- `404.html` — not-found page

No build step. Plain HTML/CSS/JS.

## Deploy with GitHub Pages
1. Push these files to the repo root (not inside a subfolder).
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Site goes live at `https://<username>.github.io/<repo>/`.

## Before launch
- **Contact form:** set the real Formspree endpoint in `index.html` (`<form action="...">`).
- **WhatsApp:** replace the number in the `wa.me/1XXXXXXXXXX` link in `index.html`.
- **About photo:** add a portrait of Anifa to the About section.

## Swap the hero image
Replace `images/hero.webp` with another image of the same name.
A ready alternative (the dark/moody bridal shot) is included as `images/hero-alt-moody.webp` —
rename it to `hero.webp` to use it.
