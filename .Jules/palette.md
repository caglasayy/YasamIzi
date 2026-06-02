## 2024-06-02 - Flutter Web Accessibility Language and Fallback
**Learning:** Flutter Web applications mount directly into an almost empty index.html, meaning standard screen reader language detection fails without an explicit HTML `lang` attribute, and users with JS disabled see a blank screen instead of a helpful fallback.
**Action:** Always explicitly add `lang="tr"` to the `<html>` tag and a styled `<noscript>` fallback to `index.html` in Flutter web projects for improved accessibility and graceful degradation.
