## 2024-06-26 - [Add Language Tag and NoScript Fallback to Flutter Web Entry]
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags for fallback are necessary for graceful degradation when JS is disabled.
**Action:** Added `lang="tr"` to the `<html>` tag and a beautifully styled `<noscript>` block with brand colors to `frontend/web/index.html`.
