# CampusMarket (`campus-market-fullstack`)

A student marketplace web application built progressively across 15 sessions for **502093 — Full-Stack Software Development** (Faculty of Information Technology, Division of Software Engineering, Ton Duc Thang University).

## Author

- **Student ID:** 524H0015

## Session 01 Scope

- Semantic HTML5 listing page (`index.html`) with 6 student listings and a natively validated post-a-listing form
- Linked listing detail page (`listing-detail.html`) sharing the same header and footer
- Shared stylesheet (`styles.css`) using `box-sizing: border-box`, `:root` CSS design tokens, visible keyboard focus rings, and a `@media print` stretch-goal stylesheet
- Local vector placeholder assets in `assets/images/` (relative paths so pages render over both `http://` and `file://`)

## Project Structure

```text
campus-market-fullstack/
├── .gitignore
├── README.md
├── index.html
├── listing-detail.html
├── styles.css
├── assets/
│   └── images/
│       ├── textbook-discrete-math.svg
│       ├── calculator-casio-580.svg
│       ├── lamp-led-desk.svg
│       ├── stand-aluminum-laptop.svg
│       ├── keyboard-keychron-k2.svg
│       └── chair-dorm-ergonomic.svg
└── docs/
    └── lighthouse-s01.md
```

## How to Run Locally

- **Direct preview:** Open `index.html` directly in a browser.
- **Local HTTP server (recommended for DevTools and Lighthouse):**
  - Python: `python -m http.server 8080 --bind 127.0.0.1`
  - Node: `npx --yes serve -l 8080 .`
  - Then visit `http://127.0.0.1:8080/index.html`

## Verification & Audit

- Static checks: 20/20 passed (semantic landmarks, heading hierarchy, relative paths, label pairing, token-only CSS below `:root`)
- Lighthouse Accessibility report recorded in [`docs/lighthouse-s01.md`](docs/lighthouse-s01.md)