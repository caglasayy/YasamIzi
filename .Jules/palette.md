## 2024-05-24 - Flutter Web A11y Container Fallbacks
**Learning:** Flutter Web applications mount into an almost empty index.html, meaning standard accessibility features like screen reader language targeting and JavaScript disabled warnings require explicit HTML attributes and <noscript> tags to prevent a blank page experience.
**Action:** Add lang="tr" to the <html> tag and a styled <noscript> block to frontend/web/index.html.
