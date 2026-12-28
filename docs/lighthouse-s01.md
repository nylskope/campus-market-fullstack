# Session 01 — Lighthouse Accessibility Audit

## Environment

- Browser: Brave
- Server URL: `http://127.0.0.1:8080`
- Date: 2026-12-28
- Author: 524H0015

## Accessibility Scores

| Page                  | Initial | Final | Notes                                            |
| --------------------- | ------- | ----- | ------------------------------------------------ |
| `index.html`          | 100     | 100   | No accessibility issues flagged on initial audit |
| `listing-detail.html` | 100     | 100   | No accessibility issues flagged on initial audit |

## Manual & Static Verification Checklist

- [x] Universal `box-sizing: border-box` and `:root` design tokens (zero raw color literals below `:root`)
- [x] Semantic landmarks (`header`, `nav`, `main`, `footer`) and single `<h1>` per page
- [x] At least 6 listing cards on `index.html`, linked to `listing-detail.html`
- [x] Non-empty `alt` text on all content images; all local `.svg` paths resolve
- [x] Every form input, select, and textarea paired with a visible `<label for>` and native HTML5 validation
- [x] Keyboard-only `Tab` order and visible focus rings verified
- [x] Sensible reading order verified with CSS disabled
- [x] Console has 0 errors and all local resources return HTTP `200`
- [x] `@media print` stretch goal verified in print preview on `listing-detail.html`
- [x] Online `validator.w3.org` pass pending service availability (checked locally via `html-validate` instead)