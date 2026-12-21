# onekilohz website

Public static website for all onekilohz Mac apps. Published with GitHub Pages from `main`:

https://onekilohz.github.io/pixtrio-site/

## Pages

- `/` and `/en/` — all-apps landing page (Pixtrio + Rightrio)
- `/pixtrio/` and `/en/pixtrio/` — Pixtrio product page
- `/rightrio/` and `/en/rightrio/` — Rightrio product page
- `/privacy.html`, `/support.html`, `/en/privacy.html`, `/en/support.html` — Pixtrio privacy and support (kept at their original URLs for the App Store listing)
- `/rightrio/privacy.html`, `/rightrio/support.html` and the matching `/en/rightrio/` pages — Rightrio privacy and support

There is no build step: edit the HTML, CSS, or assets directly and push to `main`.

## Notes

- Pixtrio’s App Store metadata links to `/`, `/en/`, `/privacy.html`, `/support.html`, `/en/privacy.html`, and `/en/support.html`; keep those paths working.
- Rightrio’s App Store privacy/support URLs are the `/rightrio/...` pages.
- The Rightrio product-page showcase image is `assets/rightrio-window-zh.webp` (Rightrio Finder Menu settings window, transparent background, 1800×1360 native Retina capture).
- The site is fully static: no cookies, analytics, external fonts, or JavaScript.
