## 2024-05-24 - Flutter Web Accessibility Fallbacks
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard accessibility features like screen reader language targeting and graceful degradation (JavaScript disabled) are completely missing unless explicitly added to the static HTML wrapper.
**Action:** Always ensure `lang` attributes (e.g., `<html lang="tr">`) and `<noscript>` tags are manually added to `index.html` when working with Flutter Web entry points.
