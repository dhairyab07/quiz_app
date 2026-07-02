## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - Dynamic ARIA Announcements
**Learning:** In SPAs where UI state is managed by toggling visibility, screen readers often miss context changes. A central ARIA live region that clears and resets content ensures dynamic updates (like quiz progress or correctness) are vocalized.
**Action:** Implement an `announce()` utility that clears and then sets `textContent` after a 100ms delay to prevent race conditions and ensure vocalization of identical consecutive updates.
