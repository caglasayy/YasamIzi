## 2026-06-10 - Flutter Web Initial Accessibility
**Learning:** Flutter Web applications mount directly into an almost empty index.html. Standard accessibility features like screen reader language targeting and graceful degradation (JavaScript disabled) are completely absent by default and must be explicitly added to the host HTML file.
**Action:** Added explicit `<html lang="tr">` attribute and a styled `<noscript>` fallback message to `frontend/web/index.html` to ensure basic accessibility standards are met before the Flutter app even initializes.
