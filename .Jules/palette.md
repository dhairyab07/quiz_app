## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - Accessible Feedback in Single-Page Apps
**Learning:** In SPAs where UI updates are handled by toggling visibility or dynamic HTML injection, screen readers often fail to announce state changes (like question updates or correctness feedback) unless a dedicated ARIA live region is used.
**Action:** Implement a central, visually hidden ARIA announcer and use a "clear-and-delay-set" pattern (clearing text then setting with 100ms delay) to ensure screen readers vocalize identical consecutive updates reliably.
