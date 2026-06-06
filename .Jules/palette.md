## 2024-06-06 - Explicit Language and JS Fallbacks for Flutter Web
**Learning:** Flutter Web applications mount into an almost empty index.html, meaning standard accessibility features like screen reader language targeting and graceful degradation without JavaScript require explicit HTML attributes (like `lang="tr"`) and `<noscript>` tags. Without them, screen readers may mispronounce the interface, and users without JS see a blank page.
**Action:** Always add `lang` to the root `<html>` tag and a localized `<noscript>` message to `index.html` for Flutter Web projects.
