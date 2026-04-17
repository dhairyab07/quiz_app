## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - Dynamic ARIA Feedback
**Learning:** In highly visual Single Page Applications where UI state transitions are handled via class toggles (like `hidden`), screen readers often lose track of context. A centralized ARIA live region that is cleared and reset ensures critical updates like correctness and progress are vocalized reliably.
**Action:** Implement a hidden ARIA announcer with `aria-live="polite"` and a helper function that resets its content before setting new messages to force re-announcement.
