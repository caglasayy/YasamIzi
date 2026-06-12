## 2024-05-24 - Accessibility and JS-Disabled Fallback in Flutter Web
**Learning:** Flutter Web applications mount into an almost empty `index.html`. This means standard accessibility features like screen reader language targeting require explicit HTML attributes (e.g., `<html lang="tr">`), and users with JS disabled receive a blank page unless a `<noscript>` tag is added.
**Action:** Always add explicit `lang` attributes and `<noscript>` fallback tags to `index.html` in Flutter Web projects.
