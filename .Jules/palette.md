## 2024-10-24 - Flutter Web HTML Accessibility
**Learning:** Flutter Web applications mount into an almost empty index.html, meaning screen readers cannot automatically detect the application language without an explicit `lang` attribute, and users without JavaScript see a blank page without a `<noscript>` fallback.
**Action:** Always add `lang="tr"` to the `<html>` tag and a styled `<noscript>` message to the `<body>` of the root `index.html` to improve accessibility and graceful degradation.
