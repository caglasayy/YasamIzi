## 2026-06-24 - Flutter Web Initial Accessibility
**Learning:** Flutter Web applications mount into an almost empty index.html, which means standard accessibility features like screen reader language targeting and JavaScript-disabled fallbacks must be explicitly added to the HTML file.
**Action:** Always ensure the `<html>` tag has the correct `lang` attribute (e.g., `lang="tr"`) and a helpful `<noscript>` tag is present for screen readers and JS-disabled environments.
