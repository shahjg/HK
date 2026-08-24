# HK Collection — Hanifa

Static website for HK Collection, a bespoke womenswear & bridal atelier by Hanifa (Edmonton, AB).

## Structure
- `index.html` — home (gallery, custom-order, atelier, about, contact)
- `product.html` — featured piece page
- `images/` — compressed WebP assets
- `404.html` — not-found page

No build step, no backend. Plain HTML/CSS/JS. Contact is handled directly through
Instagram, TikTok and email — there is no form to configure.

## Contact links (already set)
- Instagram: https://instagram.com/hkcollection.s
- TikTok: https://www.tiktok.com/@hkcollections_1
- Email: hkcollections05@gmail.com

## Deploy with Vercel + a GoDaddy domain
1. Push these files to a GitHub repo (root level).
2. In Vercel: New Project → import the repo → Deploy (no settings needed).
3. Project → Settings → Domains → add the GoDaddy domain.
4. In GoDaddy DNS, add the exact records Vercel shows you (see the chat notes).

## Swap the hero image
Replace `images/hero.webp` with another image of the same name.
`images/hero-alt-moody.webp` is an alternate hero — rename it to `hero.webp` to use it.
