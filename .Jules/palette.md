## 2024-05-24 - Flutter Web Accessibility Foundation
**Learning:** Flutter Web apps mount into an almost empty index.html, which often lacks basic accessibility foundations like screen reader language targeting and JavaScript-disabled fallbacks.
**Action:** Always ensure `<html lang="[lang]">` and `<noscript>` tags are present in the index.html for Flutter Web projects to support screen readers and provide graceful degradation.
