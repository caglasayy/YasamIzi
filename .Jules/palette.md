## 2024-05-24 - [Add language targeting and JS fallback]
**Learning:** Flutter web applications mount into an almost empty index.html, meaning that standard accessibility features like screen reader language targeting and JavaScript-disabled fallbacks are missing by default. This causes screen readers to mispronounce Turkish text and leaves users without JS stranded with a blank page.
**Action:** Always ensure `index.html` for Flutter web apps has an explicit `lang="tr"` attribute on the `<html>` tag and a styled `<noscript>` fallback in the `<body>` providing clear instructions.
