## 2024-05-24 - Flutter Web Initial Payload Accessibility
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags for fallback in `frontend/web/index.html`.
**Action:** Always verify `lang` attribute and `<noscript>` fallback tags are present in the base HTML file for Flutter web projects to ensure base accessibility before the Flutter engine initializes.
