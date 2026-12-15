# INSIGHT IN MOTION — Portfolio prototype

A responsive, single-page consumer research portfolio built from the uploaded 64-page PDF.

## Run locally

No build step or package install is required. Open `index.html` in a modern browser, or run a local server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Included interactions

- Mouse-position image reveal in the hero
- Scroll progress indicator and reveal-on-scroll sections
- Animated ticker and custom cursor on pointer devices
- Project category filters
- Full-screen navigation overlay
- Project detail overlays with selected report pages
- Responsive mobile layout and reduced-motion support

## Before publishing

1. Replace the temporary wordmark and hero statement with your name / positioning.
2. Add a portrait or a stronger personal visual to the hero.
3. Replace `hello@example.com` and the social placeholders with your real contact details.
4. Review the wording and figures in each case study against your original research files.
5. Consider adding a short English summary to every project for international recruiters.

## Notes

This prototype uses the report's own rendered page images as case-study evidence. It intentionally avoids reproducing the Lando Norris site's branding or exact visual assets; it borrows the broader principles of cinematic pacing, responsive interaction, and motion-led storytelling.

## V3 — cinematic case studies

- Case studies now open as immersive editorial pages rather than compact pop-up grids.
- Each case is paced as a sequence: full-screen title, evidence metrics, key insight, clearly qualified brand-application hypothesis, and a horizontal evidence gallery.
- Gallery supports drag / trackpad scrolling, previous-next controls, snap points and click-to-enlarge lightbox.
- A reading progress line tracks the case-study scroll position; Escape closes the lightbox and case study.
- Mobile layout and reduced-motion preferences are supported.


## Complete research archive (V4)

The site retains all 64 pages of the source PDF across the four project case studies. Each original page is included as a full-page image (`assets/page-01.jpg` through `assets/page-64.jpg`) and its extracted text is stored in `research-pages.json` and embedded into the page for in-case search and expandable transcripts. Page images are the authoritative visual source; extracted PDF text can contain OCR/layout extraction artifacts, so consult the image when exact chart labels or typography matter.

Project page ranges: Endorphin at Home (1–14), Designed to Be Obvious (15–22), Room to Grow (23–40), A Little More Alive (41–64).
