## 2024-05-24 - [Flutter Web Accessibility Basics]
**Learning:** Flutter web apps mount into an almost empty index.html, so basic a11y features like screen reader language targeting (`<html lang="tr">`) and `<noscript>` fallbacks are easily missed but critical since the entire app is JS-driven.
**Action:** Always ensure `index.html` has proper `lang` attributes and a branded `<noscript>` fallback when working with Flutter Web projects.
