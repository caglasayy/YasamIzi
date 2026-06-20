## 2024-05-24 - Screen Reader Targeting in Flutter Web
**Learning:** Flutter Web applications mount into an almost empty index.html, meaning standard accessibility features like screen reader language targeting and noscript fallbacks are completely missing by default, leaving users with disabled JS with a blank screen.
**Action:** Always explicitly add `<html lang="tr">` and `<noscript>` tags with branded styling to the base `index.html` of Flutter web projects to ensure baseline accessibility and graceful degradation.
