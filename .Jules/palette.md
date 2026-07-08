## 2024-07-08 - Language targeting and JS fallback in Flutter Web
**Learning:** Flutter Web applications mount into an empty index.html, meaning standard accessibility features like screen reader language targeting and JS disabled fallbacks are missing by default.
**Action:** Always verify explicit HTML lang attributes and noscript tags are included in the base index.html.
