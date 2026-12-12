# Frontend Developer Handoff
## Current implementation
index.html: semantic one-page brand landing. styles.css: responsive tokens, layout, mood cards and typography. app.js: mobile menu and current-year label. No framework, build step, API or frontend secrets.

## Responsibilities
Preserve Indonesian-first brand voice and truthful catalogue status. Keep content accessible without animation. Use semantic HTML, progressive enhancement and minimal dependencies. Add pages only when real content and a clear journey exist. No tracking scripts without documented purpose and privacy review.

## Conventions
CSS custom properties for tokens; class names by component/role; small defensive JavaScript; buttons for actions and anchors for navigation; visible focus and reduced-motion support; no API keys or private URLs in static files.

## Required checks
HTML validation and link check; responsive check at 320/390/768/1024/1440; keyboard-only navigation; screen-reader labels and heading order; contrast and focus states; console/network errors; no dead CTA.

## Change acceptance
A frontend change must state user impact, desktop/mobile screenshots, accessibility checks and any brand-token change. Avoid a framework until complexity warrants it.
