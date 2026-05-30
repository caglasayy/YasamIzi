## 2024-05-30 - Add HTML lang attribute and noscript fallback
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags for fallback.
**Action:** Always include language targeting and JavaScript-disabled fallbacks in the base `index.html` for Flutter web projects to ensure base-level accessibility and UX.
