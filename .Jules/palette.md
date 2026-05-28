
## 2024-05-28 - Flutter Web Entry Point Accessibility
**Learning:** Flutter web applications mount directly into an empty `index.html`. Screen readers fail to detect the correct language unless explicit HTML attributes like `<html lang="tr">` are set. Additionally, without a `<noscript>` tag, users with JavaScript disabled receive no guidance, leaving them with a blank screen.
**Action:** Always ensure the core `index.html` file in Flutter web projects includes the appropriate `lang` attribute on the `<html>` tag and a styled `<noscript>` fallback within the `<body>` to improve accessibility and basic usability for unsupported environments.
