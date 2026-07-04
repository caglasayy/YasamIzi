## 2024-07-04 - Explicit HTML Language Attribute and Noscript Fallback
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags for fallback in `frontend/web/index.html`.
**Action:** Ensure that the root `index.html` file includes the `lang="tr"` attribute for proper screen reader support, and a user-friendly `<noscript>` fallback for users with JavaScript disabled.
