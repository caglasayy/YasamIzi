## 2024-11-09 - Flutter Web Static Accessibility
**Learning:** Flutter Web apps mount entirely inside an empty `index.html`, which often lacks basic static accessibility markers like `lang` attributes on the `<html>` tag and a helpful `<noscript>` fallback, preventing screen readers from detecting the correct language initially and confusing users with disabled JavaScript.
**Action:** Always ensure the `frontend/web/index.html` has `<html lang="tr">` (or appropriate locale) and a styled `<noscript>` block.
