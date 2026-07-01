## 2024-05-24 - Flutter Web Initial Accessibility
**Learning:** Flutter Web applications mount directly into an empty index.html, meaning standard accessibility features like screen reader language targeting and noscript fallbacks are completely missing by default.
**Action:** Always add explicit HTML attributes (e.g., `<html lang="tr">`) and informative `<noscript>` tags using brand colors (#FDFDFD background, #1E293B text, #00C853 primary) to `frontend/web/index.html`.
