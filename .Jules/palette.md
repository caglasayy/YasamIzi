## 2024-05-24 - Screen Reader & JS-Disabled Accessibility in Flutter Web
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard HTML accessibility features like screen reader language targeting (`<html lang="tr">`) and `<noscript>` tags for users with disabled JS must be manually added to the root HTML shell, as the framework cannot render them dynamically without JS.
**Action:** Always ensure the base HTML file of a Flutter Web app has the correct `lang` attribute and a branded `<noscript>` fallback before deploying.
