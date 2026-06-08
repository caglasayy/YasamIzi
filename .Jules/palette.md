## 2024-06-08 - Flutter Web Base Accessibility
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags for fallback. Without these, the initial load is inaccessible and failure to load JS results in a blank white screen with no context.
**Action:** Always verify `lang` attribute and `<noscript>` fallback on the root `index.html` of Flutter Web projects.
