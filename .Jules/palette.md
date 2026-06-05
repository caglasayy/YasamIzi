## 2026-06-05 - [Language Attribute for Screen Readers]
**Learning:** Flutter Web applications mount into an empty `index.html`, so standard screen reader language targeting requires explicit HTML attributes on the document root (`<html lang="tr">`), otherwise screen readers may attempt to read Turkish content using English pronunciation rules.
**Action:** Add `<html lang="tr">` to `frontend/web/index.html` and ensure a `<noscript>` fallback is provided since the app relies entirely on JavaScript.
