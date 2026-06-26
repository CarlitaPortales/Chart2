# CHART — Membranous Nephropathy Cohort Explorer

A demo of the CHART platform (Clinical History Assembly and Regulatory Toolkit):
an interactive explorer for membranous nephropathy natural-history data
(112 patients, 15 countries). Vanilla JS + D3 v7, no build step.

## Files
- `index.html` — landing page + dashboard (self-contained; the logo is embedded)
- `mn_data.js` — the dataset (`MN_DATA`), loaded by `index.html`
- `logo.png` — the official CHART logo (also inlined in index.html; kept here as the source asset)

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish to GitHub Pages
1. Push the files to the repo root (entry file must be `index.html`).
2. Settings → Pages → Build and deployment.
3. Source: Deploy from a branch · Branch: `main` · Folder: `/ (root)` · Save.
4. After ~1 min the site is live at `https://<user>.github.io/<repo>/`.

D3 loads from a CDN and the data is a local `<script src>`, so there are no
CORS/fetch issues on Pages. Fonts (Inter, Newsreader) load from Google Fonts.

## What's in this version
- **Landing page** introducing CHART, with an "Explore the dashboard" button.
  The official CHART logo (top-right) returns to it.
- **Two modes** via the toggle at the top:
  - **Overview — all data**: the whole 112-patient sample as one population
    (no comparison, sidebar hidden).
  - **Compare cohorts**: build and contrast two groups (Cohort A vs B) with the
    left-panel filters.
- **Summary tab** (default) with plain-language insights computed from the data —
  in Overview it describes the sample; in Compare it shows an A-vs-B metric table.
- **Light, medical look & feel**; the brand navy matches the logo.
- Clearer cohort panel with an explainer and **age entered as a numeric range**.
- Sortable/searchable patient table with a proteinuria-response (Δ%) column and CSV export.
- Responsive layout; the whole sidebar scrolls so every filter is reachable;
  empty-state messages when filters match no patients.

## Logo
The official CHART logo is embedded as a base64 image (so the single HTML file is
self-contained) and also provided as `logo.png`. To update it, replace `logo.png`
and re-embed, or point the `.logo-img` CSS rule at `url('logo.png')`.

## Note on the data
`thromboembolic_event_history` is `false` for every patient, so that original chart
and table column carried no signal and were replaced with an eGFR / CKD-category
(KDIGO G-stage) view. If real thrombosis data is added later, that chart can be restored.
