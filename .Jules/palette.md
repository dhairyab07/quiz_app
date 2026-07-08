## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2026-07-08 - Central ARIA Announcer for Dynamic SPAs
**Learning:** In Single Page Applications where UI state is managed by toggling visibility (e.g., 'hidden' class) or dynamic DOM updates, screen readers often miss critical context changes like new questions or feedback.
**Action:** Implement a central ARIA live region (e.g., `#aria-announcer`) and a utility `announce()` function to manage spoken feedback for transitions, correctness, and final results.
