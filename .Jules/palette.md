## 2023-10-25 - [Accessibility Foundation for Flutter Web]
**Learning:** Flutter web applications mount into an almost empty index.html, which means critical accessibility foundations like the `lang` attribute and `<noscript>` fallbacks are easily missed but essential for screen readers and graceful degradation.
**Action:** Added `lang="tr"` and a `<noscript>` tag to `frontend/web/index.html` to ensure screen readers correctly interpret the primary language and users without JavaScript receive clear instructions.
