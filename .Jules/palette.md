
## 2024-05-24 - Flutter Web Accessibility & Fallback
**Learning:** Flutter Web applications mount into an almost empty `index.html`. Explicit HTML language tags (e.g., `<html lang="tr">`) and `<noscript>` fallbacks must be added manually, otherwise screen readers cannot determine the correct language and users without JS get a blank page.
**Action:** Always verify `index.html` in Flutter web projects for `lang` attributes and `<noscript>` fallback presence.
