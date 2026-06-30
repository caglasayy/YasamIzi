## 2026-06-30 - Flutter Web Basic Accessibility
**Learning:** Flutter Web mounts directly into an empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (`<html lang="tr">`) and `<noscript>` tags for fallback in `frontend/web/index.html`.
**Action:** Always verify `lang` attribute and `<noscript>` fallbacks in the base `index.html` for Flutter Web applications.
