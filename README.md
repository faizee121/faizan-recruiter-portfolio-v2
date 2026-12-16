# Faizan Qureshi — Recruiter-focused portfolio (V2)

A responsive static portfolio for GitHub Pages, built from the HTML/CSS/JS files you supplied.

## Included
- Recruiter-first hero and direct contact actions
- Professional experience section (Callsign, May 2022–Present)
- Selected project descriptions and technical skills
- AI Platform Engineering as a clearly labelled growth direction
- Responsive mobile navigation with keyboard Escape support
- SEO description, Open Graph metadata, canonical URL and Person structured data
- Clear CV placeholder rather than a broken download link

## Preview locally
Open `index.html` in a browser. For a local server, run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Extract the ZIP.
2. Review the accuracy checklist below.
3. Upload/replace the site files in the root of `faizee121.github.io`.
4. Commit to the branch configured for GitHub Pages.
5. Open `https://faizee121.github.io/` and test desktop and mobile.

## Before publishing — important accuracy checks
- **Name:** This version uses “Faizan Qureshi”. Confirm this is the name you want recruiters to see.
- **Official job title:** The experience section uses “Cloud / Infrastructure Operations”, confirmed by you.
- **Dates:** Callsign is shown as May 2022–Present, confirmed by you.
- **Project ownership:** The AWS regional migration is described as a contribution, not sole ownership. Keep that distinction.
- **SOC 2:** The security section describes readiness and visibility work; do not imply that you owned or certified the organisation's SOC 2 audit.
- **CUR dashboard:** Keep “Built” only if you personally built the dashboard workflow and can explain its data flow.
- **CI/CD:** Keep the implementation wording only for the parts you personally configured and can explain.
- **Certifications:** Confirm all four certifications are active/current and add public verification URLs if available.
- **CV:** To add a download, place your latest approved PDF at `assets/faizan-cv.pdf`, then add a link in the hero using `href="assets/faizan-cv.pdf"` and the `download` attribute.
- **Evidence:** Add only non-confidential screenshots or sanitized architecture diagrams. Never publish customer names, account IDs, internal URLs, secrets, IPs or production screenshots containing sensitive data.
- **Metrics:** Add numbers only when you can explain the source and measurement method.

## Files
- `index.html` — page content and metadata
- `style.css` — visual styling and responsive layout
- `script.js` — footer year and mobile navigation
- `assets/` — reserved for your approved CV and sanitized project evidence
