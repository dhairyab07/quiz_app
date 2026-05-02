## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2026-05-02 - ARIA Live Regions in Single Page Applications
**Learning:** In Single Page Applications where UI state is managed by toggling visibility (e.g., 'hidden' class), screen readers often miss context changes. A central ARIA live region that is cleared and reset ensures dynamic state changes (like question updates or feedback) are vocalized.
**Action:** Implement a visually hidden ARIA announcer and an 'announce' helper function to manage screen reader notifications across the app.
