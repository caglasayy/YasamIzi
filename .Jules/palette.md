## 2024-05-24 - Flutter Web Baseline Accessibility
**Learning:** Flutter Web mounts directly into an empty index.html, meaning standard web accessibility basics like the document language (`lang` attribute) and no-JS fallbacks (`<noscript>`) are missing by default. This leaves screen readers confused and JS-disabled users with a blank screen.
**Action:** Always add `<html lang="tr">` and a styled `<noscript>` fallback tag to `frontend/web/index.html` in Flutter web projects.
