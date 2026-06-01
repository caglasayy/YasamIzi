## 2024-06-01 - Flutter Web Initial Accessibility
**Learning:** Flutter Web applications mount into an empty `index.html`. Standard accessibility features like screen reader language targeting and noscript fallbacks are not generated automatically by Flutter and must be explicitly added to the host HTML file.
**Action:** Always verify `lang` attributes and `<noscript>` blocks in the root `index.html` of Flutter web projects to ensure base-level accessibility and graceful degradation.
