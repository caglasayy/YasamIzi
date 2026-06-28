## 2026-06-28 - [Initialization]
**Learning:** Initializing palette journal
**Action:** Created the file
## 2026-06-28 - [Flutter Web Accessibility Requirements]
**Learning:** Flutter Web applications mount directly into an almost empty index.html. Standard accessibility features like screen reader language targeting and graceful degradation (when JS is disabled) require explicit HTML attributes (e.g., `<html lang="tr">`) and `<noscript>` tags.
**Action:** Always ensure the base `index.html` file includes language targeting attributes and a styled `<noscript>` fallback for environments without JavaScript support.
