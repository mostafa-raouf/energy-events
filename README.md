# ENERGY Events Management — website

Static, bilingual (Arabic default, English secondary) company website for ENERGY Events Management,
Giza, Egypt. No build step, no external dependencies: plain HTML, one stylesheet, four images.

## Pages

- `index.html` — Arabic home (RTL): who we are, numbers, next conference, archive teaser, services, about, contact.
- `en.html` — English home (LTR).
- `conferences.html` — Arabic conference archive.
- `conferences-en.html` — English conference archive.

The language toggle in the header links each page to its counterpart.

## Editing

- Text lives directly in the HTML files; both languages are written by hand, not machine-translated.
- Anything the company still has to supply is wrapped in `<span class="ph">[...]</span>` and shows as a
  dashed, highlighted placeholder on the page.
- Colours and type are set at the top of `styles.css` (`:root`). The spectrum gradient is used only for
  rules and small accents; the page ground is deep indigo with white cards.

## Hosting

Published with GitHub Pages from this repository's root on the `main` branch.
