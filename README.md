# TechAIML Website

Jekyll website for [www.techaiml.co.uk](https://www.techaiml.co.uk) — the AFib Daily app, IoT monitoring and AI automation services, and a cattle monitoring case study.

Hosted free on **GitHub Pages** (builds Jekyll automatically — no local setup needed).

## Structure

- `index.html` — home page
- `services.html`, `about.html`, `contact.html`, `case-studies/` — inner pages (`bolusai.html` and `dashboard.html` only redirect to the case study)
- `afib-alltag-*.md` — AFib Daily privacy policy, terms of use and US health data page
- `_layouts/default.html` — shared layout (header/footer)
- `assets/css/style.css` — all styling
- `_config.yml` — site settings
- `CNAME` — custom domain for GitHub Pages

## One remaining setup step

The contact form uses [Formspree](https://formspree.io) (free). Sign up, create a form, and replace `YOUR_FORM_ID` in `contact.html` with your form ID.
