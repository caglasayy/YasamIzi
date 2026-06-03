## 2026-06-03 - Flutter Web Screen Reader & Fallback Accessibility
**Learning:** Flutter Web applications mount directly into an almost empty `index.html`, which means standard accessibility features like screen reader language targeting and JavaScript-disabled fallbacks are not handled by the Flutter framework automatically.
**Action:** Always explicitly define HTML attributes (e.g., `<html lang="tr">`) and provide a clear `<noscript>` fallback within `index.html` to ensure basic accessibility before the Flutter app even initializes.
