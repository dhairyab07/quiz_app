## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - Robust Visually Hidden Utilities
**Learning:** Relying solely on a CDN-delivered CSS framework (like Tailwind) for critical accessibility utilities like `sr-only` can lead to visual regressions if the CDN fails or if elements are dynamically injected.
**Action:** Always include a local, robust definition of `.sr-only` in the main stylesheet to ensure ARIA announcers and skip-links remain visually hidden but accessible to screen readers regardless of network or library state.
