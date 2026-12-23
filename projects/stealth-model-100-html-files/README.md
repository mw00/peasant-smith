# Stealth-model · 100 Themed Websites

One hundred self-contained websites, each with its own brand, palette,
typography, layout and voice — hotels and restaurants, editorial publications,
storefronts, dashboards, portfolios, museums, tools, travel journals, stories
and interactive microsites. Every site is a single offline HTML file with all
CSS and JavaScript inline, and ships with the exact prompt that produced it.

## Browse the gallery

**Live:** https://mw00.github.io/peasant-smith/stealth-model/

Open [`index.html`](index.html) locally too. It shows a screenshot of every
site, its title, description and prompt, with live search across all fields
(press `/` to focus). Clicking a card opens the rendered website in a new tab.

## Structure

```
├── index.html     ← gallery index (screenshot, description and prompt for every site)
├── thumbs/        ← first-frame screenshots, 001–100 (1200×750 JPEG)
├── NNN-*.html     ← the 100 standalone websites
└── NNN-*.txt      ← exact prompt, description, techniques and interaction model
```

## The rules

1. **One self-contained file per website.** `<!DOCTYPE html>` on line 1, one
   `<style>` in `<head>`, one `<script>` IIFE at the end of `<body>`.
2. **Zero external references.** No CDN, no web fonts, no images, no libraries,
   no network requests. Every site works offline by double-clicking it.
3. **Responsive to 360px.** Fluid type and layout, clean navigation at small
   widths, no horizontal overflow.
4. **A website, not an animation.** Navigation, hero, substantive themed
   sections with real copy, a working interaction, and a footer.
5. **Verified in a real browser.** Every site was rendered at desktop and phone
   widths and checked for uncaught script errors, failed requests, horizontal
   overflow, and external references.

## Companion format

Each `NNN-slug.txt` uses five fixed fields:

```
TITLE: <short title>
PROMPT: <the full creative brief, verbatim>
DESCRIPTION: <one paragraph on the intended design>
TECHNIQUES: <comma-separated visual techniques>
INTERACTION: <the intended interaction model>
```

## License

MIT — see the repository root [`LICENSE`](../../LICENSE).
