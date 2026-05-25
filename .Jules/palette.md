## 2024-05-25 - HTML Language and Noscript Fallback
**Learning:** Flutter Web applications mount into an empty `index.html`. Screen readers cannot automatically infer the language without a `lang` attribute on the `<html>` tag. Also, users without JavaScript enabled see a blank screen without a `<noscript>` fallback.
**Action:** Added `lang="tr"` to the `<html>` tag and a `<noscript>` block providing a graceful fallback message in Turkish.
