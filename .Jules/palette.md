## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - Accessible Dynamic Feedback
**Learning:** In single-page applications with highly visual transitions, dynamic content changes (like new questions or correctness feedback) are "silent" to screen readers unless explicitly announced via an ARIA live region.
**Action:** Implement an `#aria-announcer` live region and a helper function to provide concise, timely auditory feedback for all major state changes.
