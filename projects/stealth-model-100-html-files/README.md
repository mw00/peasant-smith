# Stealth-model · 100 HTML Files

One hundred self-contained HTML visual studies — generative art, physics
simulations, playable instruments and games, editorial layouts, small tools and
scenes. Every page is a single offline HTML file with all CSS and JavaScript
inline, and ships with the exact prompt that produced it.

## Browse the gallery

**Live:** https://mw00.github.io/peasant-smith/stealth-model/

Open [`index.html`](index.html) locally too. It shows a screenshot of every
page, its title, description and prompt, with live search across all fields
(press `/` to focus). Clicking a piece opens the rendered page in a new tab.

## Structure

```
├── index.html     ← gallery index (screenshot, description and prompt for every page)
├── thumbs/        ← first-frame screenshots, 001–100 (1200×750 JPEG)
├── NNN-*.html     ← the 100 standalone pages
└── NNN-*.txt      ← exact prompt, description, techniques and interaction model
```

## The rules

1. **One self-contained file per piece.** `<!DOCTYPE html>` on line 1, one
   `<style>` in `<head>`, one `<script>` IIFE at the end of `<body>`.
2. **Zero external references.** No CDN, no web fonts, no images, no libraries,
   no network requests. Every page works offline by double-clicking it.
3. **Responsive to 360px.** Fluid type and layout, `devicePixelRatio`-aware
   canvases that fit once at boot and handle resize.
4. **No post-editing.** Each piece stands on its own as a single-shot study,
   published raw with its original creative brief.
5. **Verified in a real browser.** Every page was rendered at desktop and phone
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
