## 2024-05-31 - [Flutter Web A11y & NoScript]
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags for fallback in `frontend/web/index.html`.
**Action:** Always check the root `index.html` of Flutter web projects for base HTML language attributes and ensure a `<noscript>` fallback is provided for users without JavaScript.
