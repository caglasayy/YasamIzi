## 2024-07-05 - Flutter Web Accessibility Foundations
**Learning:** Flutter Web applications mount directly into an empty index.html, meaning standard accessibility features like screen reader language targeting and JavaScript-disabled fallbacks are not provided by default and require explicit HTML configuration.
**Action:** Always ensure `<html lang="tr">` and a styled `<noscript>` fallback are present in `index.html` for Flutter web projects to support screen readers and environments without JS.
