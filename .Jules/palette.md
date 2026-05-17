## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2026-05-17 - Centralized ARIA Announcements for SPA State Changes
**Learning:** In Single Page Applications that manage UI state by toggling visibility classes (like 'hidden'), screen readers often fail to vocalize dynamic context changes. A centralized ARIA live region that is cleared before being updated with a slight delay ensures that state transitions and feedback are consistently announced.
**Action:** Implement a hidden #aria-announcer div and a helper function that resets and sets its content with a 100ms timeout for any dynamic feedback (e.g., quiz progress, correctness, or results).
