## 2024-05-24 - Accessibility baseline for Flutter Web
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (`<html lang="tr">`) and `<noscript>` tags for fallback in `frontend/web/index.html`.
**Action:** Always verify `lang` attribute and graceful `<noscript>` fallbacks exist in the root `index.html` when working on Flutter web entry points.
