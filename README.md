# Pera Tedarik

**Corporate website for a procurement service that buys on the customer's behalf.** For supermarkets, cafés and restaurants setting up or renewing a store, Pera Tedarik analyses the need, researches the market, compares suppliers and runs the purchase. The site has no online checkout: every path ends in a quote request, a phone call or WhatsApp.

![Pera Tedarik home page](docs/screenshots/home.webp)

**Live site:** https://perabayt.github.io/pera-tedarik/

## What's on the site

- Home page with the five-step process, a "buying it yourself vs. with us" comparison, the purchasing areas, the value proposition and frequently sourced products
- Mega-menu navigation across 8 categories and their sub-categories
- Category pages and individual product pages with specs and quote calls to action
- A detailed needs form ("İhtiyacınızı anlatın"), plus About and Contact pages
- Site-wide search, a floating WhatsApp button, sitemap and robots.txt

## Tech

- Next.js 16 (App Router), fully static (SSG) export
- React 19, TypeScript, Tailwind CSS 4
- lucide-react icons, Manrope and Inter
- Content lives in typed data files (categories, products, contact details), so it can be edited without touching components

## Screens

The five-step process:

![Process](docs/screenshots/process.webp)

Product page:

![Product page](docs/screenshots/product.webp)

Quote form:

![Quote form](docs/screenshots/quote-form.webp)

## Notes

- Product visuals are placeholders until real photography is added.
- This repository contains the static export served by GitHub Pages. The source code is kept in a private repository.

---

© 2026 Emirhan Erdal · [emirhanerdal.com](https://emirhanerdal.com)
