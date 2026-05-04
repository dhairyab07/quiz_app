## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2026-05-04 - SPA State Change Visibility
**Learning:** In highly visual Single Page Applications like this one, screen readers often miss critical state changes (e.g., new questions, answer feedback) that are managed by toggling visibility of elements.
**Action:** Implement a central ARIA live region (announcer) to vocalize meaningful state transitions and synchronize visual 'selected' states with the `aria-pressed` attribute for consistent accessibility.
