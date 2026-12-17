# Flow Note – website

Landing page, privacy policy and terms for the **Flow Note** iOS app.
Published at https://note.chaisz.com (GitHub Pages).

- `/` – landing page in Simplified Chinese (root; first-visit browser-language redirect)
- `/zh-Hant/`, `/en/`, `/ja/`, `/ko/`, `/de/`, `/fr/`, `/es/` – localized landing pages
- `/privacy/`, `/terms/` – privacy policy and terms of use in Simplified Chinese; each other language lives next to its landing page (`/en/privacy/`, `/ja/terms/`, …). The app opens the page matching the user's app language.
- `sitemap.xml`, `robots.txt` – SEO with hreflang alternates

The language pages are generated from one template (not committed here); edit the
generated HTML directly or regenerate from the template. The language choice is
remembered in `localStorage` (`flownote.lang`).

This repository contains only the website (no app source code).
When the app is live, set `APP_STORE_URL` at the bottom of each `index.html`.

Contact: admin@chaisz.com
