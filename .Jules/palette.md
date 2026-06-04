## 2024-05-24 - Screen Reader Language Targeting in Flutter Web
**Learning:** Flutter Web applications mount into an almost empty `index.html`. Without explicit HTML attributes on the root element, screen readers fail to detect the application's primary language (Turkish), leading to incorrect pronunciation. Additionally, users without JavaScript face a completely blank screen without `<noscript>` fallbacks.
**Action:** Always add `lang="tr"` to the root `<html>` tag and include a `<noscript>` fallback with clear instructions in `index.html` for Flutter Web projects.
