## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - Dynamic State Announcements
**Learning:** In SPAs that manage state by toggling visibility (e.g., quiz questions), screen readers often fail to vocalize context changes. A central ARIA live region that is cleared and then reset ensures all state transitions are announced.
**Action:** Implement a central `#aria-announcer` with `aria-live="polite"` and a small delay (100ms) between clearing and setting content to guarantee vocalization of consecutive or rapid updates.
