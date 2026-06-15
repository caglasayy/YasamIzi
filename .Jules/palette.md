## 2026-06-15 - Flutter Web Accessibility Baseline
**Learning:** Flutter Web applications mount into an almost empty index.html, meaning basic accessibility features like screen reader language targeting (`<html lang="tr">`) and JS-disabled fallbacks (`<noscript>`) must be manually added to the HTML template since the framework doesn't inject them automatically.
**Action:** Always ensure the entry HTML file for Flutter Web apps includes language attributes and a semantic `<noscript>` fallback before focusing on in-app widget accessibility.
